# Build a CI/CD Pipeline for the 2048 Game using AWS CodePipeline, ECS, and ECR

## Project Overview

In this project, we will construct an end-to-end CI/CD pipeline that ships a containerized build of the classic 2048 game onto AWS. Every stage, compiling the image, publishing it, and rolling it out to a scalable runtime, is handled automatically through Amazon ECS, Amazon ECR, and AWS CodePipeline.

The main activities are:

- Creating a Docker image of the 2048 game and publishing it into Amazon ECR.
- Configuring CodePipeline so that build and release stages run without manual effort.
- Rolling out the containerized game onto Amazon ECS running on the Fargate launch type.

By the end of this walkthrough, you will see how several AWS services can be stitched together into a smooth CI/CD workflow that removes repetitive manual work and delivers faster, more dependable releases.

## Steps We Will Perform

The lessons ahead are organized as follows:

1. Provision the ECS Cluster and the ECR Repository
2. Get the 2048 Game Source Ready
3. Configure CodeBuild for Continuous Integration
4. Configure CodePipeline for Continuous Deployment

## Services We Will Use

- **AWS CodePipeline:** Coordinates the whole CI/CD flow and drives the build, test, and release stages automatically. *[Automation]*
- **Amazon ECS:** Runs and supervises the containerized workload, using Fargate so no servers have to be managed. *[Deployment]*
- **Amazon ECR:** Acts as the registry that keeps and versions the Docker images consumed by the ECS tasks. *[Container Registry]*
- **AWS CodeBuild:** Takes care of the build stage, including producing the Docker image. *[Build]*
- **IAM Roles & Policies:** Provide secure, least-privilege communication between all the services in play. *[Permissions]*

## Estimated Time & Cost

- Expected duration: roughly **2–3 hours**
- Expected spend: **about $1 or less**, assuming light usage of AWS Fargate, ECR, and CodeBuild.

## Architecture Diagram

<img width="1692" height="930" alt="image" src="https://github.com/user-attachments/assets/76a1385b-5475-4700-8c66-67801c3cd8cf" />

## Final Result

Here is what the finished project looks like once everything is wired up:

<img width="1222" height="959" alt="Screenshot 2026-08-19 183135" src="https://github.com/user-attachments/assets/d4aef0d0-7d32-473e-9d2e-fe011d9e86aa" />

---

## Pre-requisites

### 1. Install Docker locally or on a throwaway EC2 instance

Run the commands below one after another to get the Docker engine set up on Ubuntu:

```bash
sudo apt-get update -y
sudo apt-get install ca-certificates curl gnupg unzip -y
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update -y
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
newgrp docker
```

Confirm the engine is alive before moving on:

```bash
docker --version
docker info
```
<img width="407" height="159" alt="Screenshot 2026-08-19 164850" src="https://github.com/user-attachments/assets/bccada79-a23e-4bb5-a5a9-8447b93caf3f" />


### 2. Fetch and set up the AWS CLI

Reference: https://aws.amazon.com/cli/

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

Verify the installation and then attach your credentials:

```bash
aws --version
aws configure
```

Supply your Access Key ID, Secret Access Key, default region (`us-east-1`), and output format (`json`) when prompted.

Double-check that the credentials resolve correctly:

```bash
aws sts get-caller-identity
```
---

## Step 1: Provision the ECR Repository and the ECS Cluster

### 1.1 Create the Amazon ECR repository

This repository is where every Docker image we build will be stored.

**Using the AWS Console:**

1. Open the AWS Management Console and search for **ECR** (Elastic Container Registry).
2. Choose **Repositories** in the left-hand menu, then click **Create repository**.
3. Leave the visibility set to **Private**.
4. Enter `2048-game-repo` as the repository name.
5. Keep tag mutability as **Mutable** and leave scan-on-push at your preference.
6. Click **Create repository**.
7. Copy the **URI** shown in the repository list — it looks like `<account-id>.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo`. You will reuse this value throughout the project.

<img width="1731" height="267" alt="Screenshot 2026-08-19 165348" src="https://github.com/user-attachments/assets/abe230ef-0677-4c6b-8881-bf77249ae6a7" />

**Or using the AWS CLI:**

```bash
aws ecr create-repository \
  --repository-name 2048-game \
  --region us-east-1
```

List it back to confirm the repository exists:

```bash
aws ecr describe-repositories --region us-east-1
```


### 1.2 Create the Amazon ECS cluster

1. Navigate to the **ECS** service in the console.
2. Select **Clusters** on the left, then press **Create cluster**.
3. Name the cluster `2048-game-cluster`.
4. Under infrastructure, pick **AWS Fargate (serverless)**.
5. Click **Create** and wait until the cluster status turns **Active**.

<img width="1397" height="601" alt="Screenshot 2026-08-19 171907" src="https://github.com/user-attachments/assets/5d627731-378c-4e2a-b58d-ff2b162b1e43" />

<img width="787" height="309" alt="Screenshot 2026-08-19 172437" src="https://github.com/user-attachments/assets/103c309f-0f94-45a6-a58e-d331b2ec8051" />

**Or using the AWS CLI:**

```bash
aws ecs create-cluster \
  --cluster-name 2048-game-cluster \
  --region us-east-1
```

**Note:** If you encounter service role error, then run this command to create service role
```bash
aws iam create-service-linked-role --aws-service-name ecs.amazonaws.com
```

### 1.3 Register the ECS task definition

1. Inside ECS, open **Task definitions** and click **Create new task definition**.
2. Set the task definition family to `2048-game-task`.
3. Choose **AWS Fargate** as the launch type.
4. Allocate `1 vCPU` and `3 GB` of memory (these are more than enough for this workload).
5. In the container section, use `2048-container` as the container name — remember this exactly, because the same string must appear in `imagedefinitions.json`.
6. For the image URI, paste `<your-ecr-repository-uri>:latest`.
7. Map container port `80` over TCP.
8. Click **Create**.

### 1.4 Create the ECS service

1. Open the `2048-game-cluster` cluster and go to the **Services** tab, then hit **Create**.
2. Set the launch type to **Fargate**.
3. Select the `2048-game-task` family with the latest revision.
4. Name the service `2048-service`.
5. Set the desired task count to `1`.
6. Pick your VPC along with at least two public subnets.
7. Attach a security group that permits inbound traffic on port `80` from `0.0.0.0/0`.
8. Turn **Public IP** on so the game can be reached from the internet.
9. Click **Create** and wait for the task to reach the **Running** state.

<img width="1664" height="218" alt="Screenshot 2026-08-19 173510" src="https://github.com/user-attachments/assets/027fe73c-75e3-446f-9edf-4a5fe83bdfb4" />

---

## Step 2: Get the 2048 Game Source Ready

### 2.1 Clone the repository

```bash
git clone https://github.com/Aatika-K/cicd-pipeline-for-20248-game.git
cd cicd-pipeline-for-20248-game
```

### 2.2 Build the Docker image

```bash
docker build -t 2048-game .
```

### 2.3 Tag the image against your ECR repository

```bash
docker tag 2048-game:latest <ECR_URI>:latest
```

### 2.4 Log in to Amazon ECR

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ECR_URI>
```

You should see a `Login Succeeded` message.

<!-- SCREENSHOT: Add a screenshot of the "Login Succeeded" message -->

### 2.5 Push the image up to ECR

```bash
docker push <ECR_URI>:latest
```

### 2.6 Add the `buildspec.yaml` file

Place this file at the root of the repository so CodeBuild knows what to execute:

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <your-ecr-repository-uri>
  build:
    commands:
      - echo Building the Docker image...
      - docker build -t <image-name> .
      - echo Tagging the Docker image...
      - docker tag <image-name>:latest <your-ecr-repository-uri>:latest
  post_build:
    commands:
      - echo Pushing the Docker image to Amazon ECR...
      - docker push <your-ecr-repository-uri>:latest
      - echo Creating imagedefinitions.json file for ECS deployment...
      - echo '[{"name":"<container-name>","imageUri":"<your-ecr-repository-uri>/<repository-name>:latest"}]' > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

Swap the placeholders for your own values, then commit and push the file:

```bash
git add buildspec.yaml
git commit -m "Add buildspec for CodeBuild"
git push origin main
```

---

## Step 3: Configure CodeBuild for Continuous Integration

### 3.1 Build the IAM role for CodeBuild

1. Head over to the **IAM** console and open **Roles → Create role**.
2. Choose **AWS service** as the trusted entity and pick **CodeBuild** as the use case.
3. Attach the following managed policies:

   - `AmazonEC2ContainerRegistryFullAccess`
   - `AWSCodeBuildDeveloperAccess`
   - `AmazonS3FullAccess`

4. Name the role something like `CodeBuild-2048-Role` and create it.

### 3.2 Attach the inline policy

Open the role you just created, choose **Add permissions → Create inline policy**, switch to the JSON editor, and paste the document below (replace the account ID with your own):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ecs:UpdateService",
                "ecs:DescribeServices"
            ],
            "Resource": "arn:aws:ecs:us-east-1:905418145428:service/2048-game-cluster/2048-service"
        }
    ]
}
```


### 3.3 Create the CodeBuild project

1. Open the **CodeBuild** console and click **Create build project**.
2. Give the project the name `2048-game-build`.
3. Under **Source**, select **GitHub** and connect your account, then choose your forked/cloned repository and the `main` branch.
4. In the **Environment** section:
   - Managed image, operating system **Amazon Linux**
   - Runtime: **Standard**
   - Image: the latest standard image available
   - Environment type: **Linux**
   - Tick **Privileged** — this is mandatory for building Docker images.
   - Service role: pick the existing `CodeBuild-2048-Role`.
5. Under **Buildspec**, keep **Use a buildspec file** so it picks up `buildspec.yaml` from the repo root.
6. Click **Create build project**.

### 3.4 Trigger a test build

Press **Start build** and watch the phase logs. Every phase should finish with a **Succeeded** status.

<img width="1452" height="788" alt="Screenshot 2026-08-19 180744" src="https://github.com/user-attachments/assets/87d1ffce-f25d-4dc4-b69d-419e8f9f0ef3" />

---

## Step 4: Configure CodePipeline for Continuous Deployment

### 4.1 Create the pipeline

1. Open the **CodePipeline** console and click **Create pipeline**.
2. Name it `2048-game-pipeline`.
3. Allow CodePipeline to generate a **new service role**, or reuse an existing one if you prefer.
4. Leave the advanced settings at their defaults (a new S3 bucket will be created as the artifact store).
5. Click **Next**.


### 4.2 Add the Source stage

1. Source provider: **GitHub (Version 2)**.
2. Create or select a **connection** to GitHub and authorize it.
3. Choose your repository and the `main` branch.
4. Keep the detection option as **Start pipeline on source code change** (webhook based).
5. Click **Next**.

### 4.3 Add the Build stage

1. Build provider: **AWS CodeBuild**.
2. Region: `us-east-1`.
3. Project name: `2048-game-build`.
4. Build type: **Single build**.
5. Click **Next**.

### 4.4 Add the Deploy stage

1. Deploy provider: **Amazon ECS**.
2. Region: `us-east-1`.
3. Cluster name: `2048-game-cluster`.
4. Service name: `2048-service`.
5. Image definitions file: `imagedefinitions.json`.
6. Click **Next**, review everything, then choose **Create pipeline**.


### 4.5 Watch the pipeline run

Once created, the pipeline kicks off immediately. All three stages — Source, Build, and Deploy — should turn green.

<img width="1118" height="446" alt="Screenshot 2026-08-19 182813" src="https://github.com/user-attachments/assets/b8519d2c-74f3-4119-9eb3-26c8e22cd64d" />

---

## Step 5: Verify the Deployment

1. Return to the **ECS** console and open `2048-game-cluster → 2048-service → Tasks`.
2. Click the running task and copy its **Public IP**.
3. Paste `http://<public-ip>` into your browser — the 2048 game should load.

<img width="1222" height="959" alt="Screenshot 2026-08-19 183135" src="https://github.com/user-attachments/assets/13bda45d-4f4e-413b-855a-cbc987e05fc6" />


### Test the end-to-end automation

Make a small change in the source (for example, edit the page title), then commit and push it:

```bash
git add .
git commit -m "Test CI/CD pipeline"
git push origin main
```

CodePipeline should start on its own, rebuild the image, publish it to ECR, and roll the new revision out to ECS.

---

## Step 6: Clean Up Resources 

Tear everything down so you don't keep accruing charges:

```bash
# Delete the ECS service
aws ecs update-service --cluster 2048-game-cluster --service 2048-service --desired-count 0 --region us-east-1
aws ecs delete-service --cluster 2048-game-cluster --service 2048-service --force --region us-east-1

# Delete the ECS cluster
aws ecs delete-cluster --cluster 2048-game-cluster --region us-east-1

# Delete the ECR repository along with its images
aws ecr delete-repository --repository-name 2048-game --force --region us-east-1
```

Also remove these from the console:

- The CodePipeline pipeline (`2048-game-pipeline`)
- The CodeBuild project (`2048-game-build`)
- The S3 artifact bucket created by CodePipeline
- The IAM roles created for CodeBuild and CodePipeline


---

## Troubleshooting 

| Problem | Likely Cause | Fix |
|---|---|---|
| `Cannot perform an interactive login from a non TTY device` | ECR login command formed incorrectly | Recheck the `aws ecr get-login-password` pipe and your region |
| Docker build fails inside CodeBuild | Privileged mode is off | Enable the **Privileged** flag in the CodeBuild environment settings |
| Deploy stage fails to find the image | Container name mismatch | Ensure the `name` in `imagedefinitions.json` matches the ECS container name exactly |
| Task starts then immediately stops | Bad image URI or port mapping | Inspect the CloudWatch logs for the task and confirm port `80` is exposed |
| Game URL will not load | Security group blocking traffic | Allow inbound TCP `80` from `0.0.0.0/0` and confirm the task has a public IP |

---

## Summary

Across this project we:

- Set up an ECR repository to hold our Docker images
- Spun up an ECS Fargate cluster, task definition, and service
- Containerized the 2048 game and pushed the first image manually
- Wired CodeBuild to build and publish images from a `buildspec.yaml`
- Chained Source, Build, and Deploy stages together in CodePipeline
- Confirmed that a plain `git push` now delivers the change all the way to production

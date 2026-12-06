---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---


### Week 8 Objectives:

* Learn how to package and deploy applications using Docker Containers.
* Learn and deploy containerized applications on Amazon Elastic Container Service (ECS).
* Build an automated CI/CD pipeline to deploy applications to Amazon ECS.
* Automate application deployment to Amazon EC2 using AWS CodePipeline.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Deploy Application on Docker Container:** <br>&emsp; + Understand Docker architecture, Dockerfile, Docker Image, and Docker Container. <br>&emsp; + Write a Dockerfile to package the application and build a Docker Image. <br>&emsp; + Run, test, and manage containers on local/EC2 environments. | 16/11/2026 | 16/11/2026 | <https://000015.awsfcaj.com/> |
| Tue | - **Deploy Applications on Amazon ECS:** <br>&emsp; + Understand core Amazon ECS components: Cluster, Task Definition, Service, and ECR (Elastic Container Registry). <br>&emsp; + Push Docker Image to Amazon ECR. <br>&emsp; + Create a Task Definition, configure an ECS Cluster, and deploy a Service to run the containerized application. | 17/11/2026 | 17/11/2026 | <https://000016.awsfcaj.com/> |
| Wed | - **Deploy CI/CD with ECS Container:** <br>&emsp; + Understand the CI/CD workflow integrated with Amazon ECS. <br>&emsp; + Configure AWS CodeCommit/GitHub and CodeBuild (`buildspec.yml`) to automatically build and push images to ECR. <br>&emsp; + Configure CodePipeline to automatically update the ECS Service upon source code changes. | 18/11/2026 | 18/11/2026 | <https://000017.awsfcaj.com/> |
| Fri | - **Deploy Applications to EC2 with AWS CodePipeline:** <br>&emsp; + Learn how to integrate AWS CodePipeline and AWS CodeDeploy for EC2 deployments. <br>&emsp; + Prepare an EC2 instance with the CodeDeploy Agent installed and appropriate IAM Roles configured. <br>&emsp; + Write `appspec.yml` and deployment scripts, and test automated deployments on new commits. | 20/11/2026 | 20/11/2026 | <https://000023.awsfcaj.com/> |

### Week 8 Achievements:

* **Packaging and Deploying Applications with Docker:**
  * Mastered writing Dockerfiles, optimizing Docker Image sizes, and managing container lifecycles.
  * Successfully packaged and ran applications in an isolated and consistent container environment.

* **Running Containers on Amazon ECS:**
  * Understood Amazon ECS architecture and how to securely store and manage images in Amazon ECR.
  * Successfully deployed applications to an ECS Cluster via Task Definitions and ECS Services, ensuring availability.

* **Automating Deployments (CI/CD) for ECS and EC2:**
  * Built a complete CI/CD pipeline using AWS CodeBuild and AWS CodePipeline to automatically build Docker Images, push them to ECR, and update the ECS Service.
  * Set up an automated deployment workflow to Amazon EC2 using AWS CodePipeline and CodeDeploy (`appspec.yml`), reducing manual effort and minimizing release errors.

# django-task-manager-aws-ecs-ci-cd
Production-style Django Task Manager deployed on AWS ECS Fargate with Docker, Amazon ECR, CodePipeline, CodeBuild, Application Load Balancer, Amazon RDS PostgreSQL and AWS Secrets Manager.

# Django Task Manager – AWS Containerized CI/CD Deployment

A Django-based Task Management application containerized using Docker and deployed on **Amazon ECS Fargate**, with an automated CI/CD pipeline using AWS CodePipeline, CodeBuild and Amazon ECR.

The application uses Amazon RDS PostgreSQL for persistent data storage and AWS Secrets Manager for secure database credential management.

## Architecture

**GitHub → AWS CodePipeline → AWS CodeBuild → Amazon ECR → Amazon ECS Fargate → Application Load Balancer**

The application connects to Amazon RDS PostgreSQL, with database credentials managed through AWS Secrets Manager.

## AWS Services and Technologies

| Service / Technology | Purpose |
|---|---|
| Python and Django | Application development |
| Docker | Application containerization |
| Amazon ECR | Private Docker image repository |
| AWS CodePipeline | CI/CD workflow orchestration |
| AWS CodeBuild | Docker image build and push |
| Amazon ECS Fargate | Managed container deployment |
| Application Load Balancer | Application traffic distribution |
| Amazon RDS PostgreSQL | Persistent relational database |
| AWS Secrets Manager | Secure database credential management |
| AWS IAM | Service roles and access permissions |
| Amazon CloudWatch | AWS resource and application monitoring |

## CI/CD Workflow

1. Developer pushes application changes to the GitHub repository.
2. AWS CodePipeline detects the source change.
3. AWS CodeBuild retrieves the source code and builds the Docker image.
4. The image is tagged and pushed to Amazon ECR.
5. CodeBuild generates `imagedefinitions.json` containing the new image URI.
6. CodePipeline triggers the Amazon ECS deployment action.
7. ECS updates the service with the new task definition revision and deploys the updated container.
8. The Application Load Balancer routes application traffic to the ECS tasks.

## Application Infrastructure

### Containerization
- Packaged the Django application using Docker.
- Configured the container to run the Django application using Gunicorn.
- Used Amazon ECR as the private container image registry.

### ECS Deployment
- Deployed the application using Amazon ECS Fargate.
- Configured an ECS service to manage application tasks.
- Integrated an Application Load Balancer for application access.
- Configured target group health checks for application availability.

### Database and Security
- Used Amazon RDS PostgreSQL for persistent application data.
- Managed database credentials using AWS Secrets Manager.
- Configured application access to database credentials through the ECS task configuration.
- Used IAM roles to control access between AWS services.
- Kept database connectivity within the AWS network rather than exposing the database publicly.

## Repository Structure

```text
django-task-manager/
├── config/
├── tasks/
├── templates/
├── static/
├── manage.py
├── requirements.txt
├── Dockerfile
├── docker-script.sh
├── docker-compose.yml
├── buildspec.yml
├── .env.example
└── .gitignore
```

## Key Implementation Highlights

- Automated Docker image build and deployment triggered by GitHub pushes.
- Integrated AWS CodeBuild with Amazon ECR.
- Automated ECS service updates through CodePipeline.
- Separated application hosting from database hosting.
- Used AWS Secrets Manager instead of hardcoding database credentials.
- Configured load balancing and health checks for the containerized application.

## Deployment Result

Successfully implemented an automated deployment workflow where application changes pushed to GitHub trigger Docker image creation, ECR publishing and deployment to the ECS Fargate service.

## Learning Outcomes

This project provided practical experience in:
- AWS container orchestration with ECS Fargate.
- Docker-based application deployment.
- AWS CI/CD pipeline implementation.
- IAM role-based service integration.
- Secure database credential management.
- Application load balancing and health monitoring.

## Future Enhancements

- HTTPS using AWS Certificate Manager.
- Custom domain integration with Amazon Route 53.
- Automated testing and security scanning in the CI/CD pipeline.
- Infrastructure provisioning using Terraform.
- Enhanced monitoring and alerting.

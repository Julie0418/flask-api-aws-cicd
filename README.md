# Flask API on AWS with Full CI/CD Pipeline

A Flask REST API deployed to AWS ECS Fargate, with infrastructure provisioned by CloudFormation and a complete CI/CD pipeline from GitHub to production-style deployment on AWS.

## API Endpoints
- `GET /` — welcome message
- `GET /host` — container hostname
- `GET /ip` — container IP address

## Architecture
- **Application:** Python Flask API, containerized with Docker
- **Infrastructure (CloudFormation, `wildrydes-iac.yml`):** AWS VPC with public/private subnets, Application Load Balancer, ECS Fargate cluster and service
- **CI/CD:** AWS CodePipeline + CodeBuild + CodeDeploy, connected to this GitHub repository via a CodeStar connection — code push triggers build, ECR image push, and ECS deployment
- **Registry:** Amazon ECR (`devops-ecr`)

## Tech Stack
Python · Flask · Docker · AWS CloudFormation · ECS Fargate · CodePipeline · CodeBuild · CodeDeploy · ECR

## Key Files
| File | Purpose |
|---|---|
| `app.py` | Flask API |
| `Dockerfile` | Container image definition |
| `wildrydes-iac.yml` | CloudFormation infrastructure + pipeline |
| `buildspec.yml` | CodeBuild build specification |

## Deploy
```bash
docker build -t flask-api .
docker run -p 80:80 flask-api

# Provision infrastructure and pipeline
aws cloudformation deploy --template-file wildrydes-iac.yml --stack-name flask-api-stack --capabilities CAPABILITY_IAM
```
After provisioning, pushes to this repository flow through CodePipeline for automated build and deployment.

## Author
Julekha Khatoon — Cloud & IT Support, Oshawa, Canada

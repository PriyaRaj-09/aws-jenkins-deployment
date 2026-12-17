
# AWS EC2 Automated Deployment Using Terraform and Jenkins

## Project Overview

This project demonstrates an automated CI/CD pipeline that deploys a static website to an AWS EC2 instance using Jenkins, GitHub, Terraform, and Nginx.

Whenever changes are pushed to the GitHub repository, Jenkins detects the changes through SCM polling, checks out the latest code, deploys the website, and verifies the deployment.

## Technologies Used

- AWS EC2
- Terraform
- Jenkins
- Git and GitHub
- Nginx
- Linux (Amazon Linux 2023)
- HTML

## Architecture

Developer → GitHub → Jenkins → EC2 → Nginx → Website

## Project Workflow

1. Provisioned AWS infrastructure using Terraform.
2. Configured an EC2 instance running Amazon Linux 2023.
3. Installed and configured Jenkins and Nginx.
4. Connected Jenkins to the GitHub repository.
5. Created a Jenkins pipeline using a Jenkinsfile.
6. Configured SCM polling to detect GitHub changes.
7. Automated website deployment to the Nginx web directory.
8. Verified deployment using curl.

## Jenkins Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves source code from GitHub |
| Verify | Checks project files |
| Deploy | Copies index.html to the Nginx web directory |
| Verify Deployment | Checks the website using curl |

## Repository Structure

```text
aws-jenkins-deployment/
├── .gitignore
├── .terraform.lock.hcl
├── Jenkinsfile
├── index.html
└── main.tf
```

## Deployment Verification

The pipeline successfully:
- Retrieved code from GitHub.
- Detected a new commit automatically.
- Deployed the updated website.
- Verified the website using curl.
- Completed with `Finished: SUCCESS`.

## Key Learning Outcomes

- AWS infrastructure provisioning with Terraform.
- Jenkins pipeline creation using Declarative Pipeline.
- GitHub integration and SCM polling.
- Automated website deployment.
- Linux permissions and deployment access management.
- CI/CD troubleshooting and verification.

## Future Improvements

- Add automated testing.
- Integrate a secure GitHub webhook.
- Introduce monitoring and logging.
- Implement Terraform infrastructure provisioning through Jenkins.

## Author

DevOps & Cloud Engineering Portfolio Project

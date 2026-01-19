PHP Deployment with Jenkins

This repository demonstrates a basic CI/CD pipeline for deploying a PHP application using Jenkins. The project uses a Jenkins Declarative Pipeline defined in a Jenkinsfile to automate source code checkout from GitHub and deploy the application to an Apache web server running on a Linux system.

The pipeline consists of a checkout stage that pulls code from the main branch and a deployment stage that copies application files to Apache’s web root directory (/var/www/html). The deployed PHP application displays a simple message confirming successful deployment via Jenkins.

This project serves as a beginner-friendly example of Jenkins-based automation and continuous deployment for PHP applications in a DevOps workflow.

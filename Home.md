Welcome to the ie-bank-infra wiki!
# Software Requirements Specification (SRS) for Infrastructure
### Introduction
The infrastructure of the IE Bank application involves setting up the necessary cloud resources and services to host and manage the front-end and back-end of the application.

**Constraints**
Technology stack: Azure CLI, Azure Bicep
Cloud platform: Microsoft Azure
Hosting: Azure App Service, Azure Database for PostgreSQL
Development and production environments

**General System Description**
The infrastructure system is responsible for provisioning and managing the cloud resources required for hosting and running the front-end and back-end of the IE Bank application.

**System**
Development environment: Local development using Azure CLI and Bicep.
Production environment: Microsoft Azure cloud platform.

**System Architecture Design**
Utilizes Azure resources to host the web app services and database.
Uses Azure Bicep templates for infrastructure as code.

**Release Strategy & Environments Design**
Codebase is managed on GitHub.
Deployment environments include local development and Azure cloud for production.
GitHub Actions are used for CI/CD.

**Functional Requirements**
Provision Azure resources for the front-end and back-end.
Set up Azure App Service Plans for hosting web apps.
Create Azure App Services for the front-end and back-end.
Provision an Azure Database for PostgreSQL to store data.
Configure environment variables for different deployment environments.
Enable CI/CD for automatic deployment.

**Interface Requirements**
Interface with Azure CLI and Azure Bicep for resource provisioning.
Utilize environment variables for configuring web app settings.

**Non-functional Requirements**
Resource Efficiency: Ensure optimal resource allocation in Azure.
Scalability: Support horizontal and vertical scaling for web apps.
Security: Implement secure configurations and access controls.
High Availability: Ensure the availability of web apps and the database.
Disaster Recovery: Implement backup and recovery strategies for the database.
Performance: Optimize for minimal latency and high throughput.

**System Maintenance and Support**
Regular updates for resource scaling and optimization.
Monitoring for resource performance and cost management.
Environment-specific configurations for development and production.

**Software Quality Assurance (SQA) Requirements**
Automated deployment using GitHub Actions.
GitHub Secrets for secure credential management.
Azure Application Insights for monitoring infrastructure performance.

**Test Plan**
Define test cases for infrastructure provisioning.
Verify Azure resource creation, web app deployment, and database setup.
Test resource scaling and failover scenarios.
Ensure environment-specific configurations are correctly applied.
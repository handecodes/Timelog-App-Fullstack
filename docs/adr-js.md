# ADR & System Design – Fullstack Application Deployment (K5)

## Overview

This document describes the architectural and technical decisions made for deploying the fullstack application to Microsoft Azure. It covers hosting, CI/CD, security, monitoring, frontend/backend communication, and AI integration. The purpose of this ADR is to explain the reasoning behind the chosen technologies and demonstrate how the solution fulfills the assignment requirements.

---

# System Overview

The application consists of three main components:

* **Frontend** – A client-side web application responsible for the user interface.
* **Backend API** – An ASP.NET Core Web API providing authentication, business logic, and database access.
* **Database** – Stores application data used by the backend.

The backend is deployed as a Docker container in Azure, while the frontend is hosted as a static web application. Communication between the frontend and backend occurs through HTTPS REST endpoints.

---

# Hosting Decision

## Decision

The backend is hosted using **Azure Container Apps**, while the frontend is hosted using **Azure Static Web Apps** (or Azure Blob Storage Static Website if Static Web Apps are unavailable).

## Motivation

Azure Container Apps were selected because they:

* Provide native support for Docker containers.
* Scale automatically depending on demand.
* Support Managed Identity without additional configuration.
* Require minimal infrastructure management.
* Scale to zero, reducing costs for development environments.

The frontend is hosted separately because it only contains static files and does not require server-side processing.

## Consequences

This architecture separates frontend and backend concerns while allowing each service to scale independently.

---

# Containerization

## Decision

The backend uses a **multi-stage Docker build**.

### Build stage

* Restore NuGet packages.
* Compile the application.
* Run tests.
* Publish the application.

### Runtime stage

* Copy only the published output.
* Run using the lightweight ASP.NET runtime image.

## Motivation

Using multi-stage builds:

* Produces smaller container images.
* Removes unnecessary SDK components.
* Reduces deployment time.
* Minimizes the attack surface.

---

# CI/CD Pipeline

## Decision

GitHub Actions is used to automate Continuous Integration and Continuous Deployment.

### CI

Every push or Pull Request triggers:

* Restore dependencies
* Build the solution
* Execute automated tests

If any test fails, deployment is prevented.

### CD

After successful CI on the `main` branch:

* Build Docker image
* Tag image using:

  * Commit SHA
  * `latest`
* Push image to Azure Container Registry
* Deploy automatically to Azure Container Apps

## Motivation

Automating deployment ensures:

* Faster releases
* Fewer manual mistakes
* Consistent deployments
* Full traceability through commit-based image tags

---

# Secret Management

## Decision

Sensitive configuration values are stored in **Azure Key Vault**.

Examples include:

* JWT signing key
* Database connection string
* AI API key
* External service credentials

The application retrieves these secrets at runtime.

## Local Development

Sensitive values are stored using **.NET User Secrets** or local environment variables.

## Production

Secrets are loaded directly from Azure Key Vault.

## Motivation

This prevents secrets from being committed to source control or exposed in deployment pipelines.

---

# Managed Identity and RBAC

## Decision

The deployed backend uses a **System Assigned Managed Identity**.

The identity is granted only the permissions required:

* **Key Vault Secrets User**
* **AcrPull**

## Motivation

This follows the Principle of Least Privilege.

Benefits include:

* No stored passwords
* No service principals to manage
* Automatic credential rotation
* Reduced attack surface

---

# Monitoring and Logging

## Decision

Application monitoring is implemented using:

* Azure Log Analytics
* Azure Monitor
* Application Insights

The system records:

* HTTP requests
* Exceptions
* Dependency calls
* Response times
* Container logs

## Motivation

These tools make it easier to:

* Diagnose deployment failures
* Investigate runtime exceptions
* Measure application performance
* Monitor production health

---

# Frontend ↔ Backend Integration

## Decision

The frontend communicates with the backend through a configurable API base URL.

The production endpoint is provided through configuration rather than hardcoded values.

CORS is configured to allow only the deployed frontend domain.

## Motivation

This improves security and allows different environments (Development, Testing, Production) to use different backend endpoints without changing the application code.

---

# AI Integration

## Decision

The application integrates an external AI service through the backend API.

The frontend never communicates directly with the AI provider.

Instead:

1. The frontend sends a request to the backend.
2. The backend validates the request.
3. The backend forwards it to the AI service.
4. The response is returned to the frontend.

The AI API key is stored securely in Azure Key Vault.

## Error Handling

The implementation includes:

* Timeout handling
* Validation of user input
* Structured error responses
* Logging of failed requests

## Motivation

Using the backend as a proxy protects API keys and allows additional validation before external requests are made.

---

# Security Strategy

Several security measures have been implemented:

* HTTPS-only communication
* JWT authentication
* Secrets stored in Azure Key Vault
* Managed Identity for Azure authentication
* RBAC following least privilege
* CORS restricted to trusted origins
* No secrets stored in source control
* Automated deployment only after successful tests

These decisions reduce the likelihood of credential leaks and unauthorized access.

---

# Deployment Environments

Two environments are maintained.

## Local

* Local database
* User Secrets
* Local configuration
* Docker Compose (optional)

## Production

* Azure Container Apps
* Azure Key Vault
* Azure Container Registry
* Managed Identity
* Azure Monitor

Keeping environments separate minimizes configuration errors and protects production resources.

---

# Trade-offs

## Azure Container Apps

### Advantages

* Container-native
* Automatic scaling
* Simple deployment
* Low operational overhead

### Disadvantages

* Slightly more complex networking than App Service
* Requires Azure Container Registry

---

## Azure Key Vault

### Advantages

* Secure secret management
* Centralized configuration
* Automatic access control

### Disadvantages

* Slightly increased startup complexity
* Additional Azure resource to manage

---

## GitHub Actions

### Advantages

* Integrated with GitHub repositories
* Easy automation
* Supports Infrastructure as Code workflows

### Disadvantages

* Workflow debugging can require additional logging
* Initial configuration takes time

---

# Conclusion

The selected architecture provides a secure, scalable, and maintainable deployment platform for the application. By combining Azure Container Apps, GitHub Actions, Azure Key Vault, Managed Identity, and Azure monitoring services, the solution satisfies the assignment requirements while following modern DevOps and cloud security practices. The automated CI/CD pipeline ensures reliable deployments, Key Vault protects sensitive information, monitoring supports troubleshooting in production, and the AI integration demonstrates secure interaction with external services.

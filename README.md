# Waso Strategy Website — CI/CD Deployment on Amazon EKS using Jenkins, Docker & Docker Hub

A static business website deployed on **Amazon Elastic Kubernetes Service (Amazon EKS)** using an automated CI/CD pipeline with **GitHub, Jenkins, Docker, and Docker Hub**.

> **Project:** EKS-Jenkins-DockerHub-Deployment  
> **Application:** Waso Strategy Website  
> **Container Registry:** Docker Hub  
> **Orchestration:** Amazon EKS  
> **Source Control:** GitHub

## Project overview

This project demonstrates how to automate the deployment of a Dockerized website on Amazon EKS using Jenkins CI/CD.

The website source code is maintained in GitHub. Whenever a developer pushes new changes to the repository, GitHub sends a webhook notification to Jenkins.

Jenkins executes the configured pipeline, builds a Docker image, pushes the image to Docker Hub, and deploys the updated application to Amazon EKS using Kubernetes deployment and service manifests.

The project uses the following infrastructure and components:

- **GitHub** — Stores the application source code.
- **EC2** — Hosts Jenkins.
- **Jenkins Controller** — Manages CI/CD jobs and pipeline execution.
- **Jenkins Agent** — Executes assigned build and deployment tasks.
- **Docker** — Builds the website container image.
- **Docker Hub** — Stores and manages Docker images.
- **Amazon EKS** — Runs and manages the containerized application.
- **Kubernetes** — Manages application deployments, pods, services, and scaling.

## Architecture

![EKS Jenkins DockerHub Architecture](screenshots/00-architecture.png)

### CI/CD deployment flow

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B -->|Push Event / Webhook| C[Jenkins Controller]
    C --> D[Jenkins Agent]
    D --> E[Build Docker Image]
    E --> F[Push Image to Docker Hub]
    F --> G[Amazon EKS Cluster]
    G --> H[Kubernetes Deployment]
    H --> I[Application Pods]
    I --> J[Kubernetes LoadBalancer Service]
    J --> K[Public Website Access]

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#f3e8ff,stroke:#9333ea
    style C fill:#dbeafe,stroke:#2563eb
    style D fill:#dbeafe,stroke:#2563eb
    style F fill:#ffedd5,stroke:#ea580c
    style G fill:#d1fae5,stroke:#059669
    style K fill:#dcfce7,stroke:#16a34a
```

### Deployment workflow

1. Developer makes changes to the Waso Strategy Website.
2. Updated source code is pushed to the GitHub repository.
3. GitHub webhook triggers the Jenkins pipeline.
4. Jenkins Controller receives the webhook event.
5. Jenkins assigns the configured execution work to its connected agent.
6. Jenkins Agent builds the Docker image using the Dockerfile.
7. The Docker image is tagged and pushed to Docker Hub.
8. Jenkins connects to the Amazon EKS cluster.
9. Kubernetes deployment uses the Docker Hub image to run the application.
10. Kubernetes LoadBalancer Service exposes the deployed website.
11. Users access the website through the LoadBalancer DNS address.

## Technology stack

| Area | Technology | Purpose |
|---|---|---|
| Website | HTML, CSS, JavaScript | Website frontend |
| Source control | Git, GitHub | Version control and code management |
| CI/CD | Jenkins | Automates build and deployment |
| Build infrastructure | Amazon EC2 | Hosts Jenkins controller and agent |
| Containerization | Docker, Dockerfile | Builds application container images |
| Container registry | Docker Hub | Stores Docker images |
| Container orchestration | Amazon EKS | Manages Kubernetes workloads |
| Container management | Kubernetes | Manages pods and deployments |
| Deployment configuration | YAML | Defines Kubernetes resources |
| Application access | LoadBalancer Service | Exposes the application |
| Cloud platform | AWS | Provides cloud infrastructure |

## Repository contents

The project repository contains the Waso Strategy Website source code, Docker configuration, Kubernetes deployment manifests, and project documentation.

```text
EKS-Jenkins-DockerHub-Deployment/
│
├── css/
│   └── styles.css
│
├── images/
│   └── website-images
│
├── js/
│   └── scripts.js
│
├── index.html
├── about.html
├── contact.html
│
├── Dockerfile
│
├── k8s/
│   ├── deployment.yml
│   └── service.yml
│
├── screenshots/
│   ├── 00-architecture.png
│   ├── 01-website-homepage.webp
│   ├── 02-ec2-instances.webp
│   ├── 03-eks-cluster.webp
│   ├── 04-eks-load-balancer.webp
│   ├── 05-eks-worker-nodes.webp
│   ├── 06-eks-autoscaling.webp
│   ├── 07-kubernetes-deployment.webp
│   ├── 08-kubernetes-pods.webp
│   ├── 09-kubernetes-service.webp
│   ├── 10-jenkins-dashboard.webp
│   ├── 11-jenkins-pipeline.webp
│   ├── 12-dockerhub-image.webp
│   └── 13-deployed-website.webp
│
└── README.md
```

*Note: Keep the actual repository filenames unchanged. The tree above illustrates the documented project structure; adjust website asset filenames and screenshot extensions to match your repository.*

## Implementation summary

### 1. EC2 instances setup

Created EC2 instances to host the Jenkins Controller and Jenkins Agent.

The instances provide the build and deployment environment for the CI/CD workflow.

![EC2 Instances](screenshots/02-ec2-instances.webp)

### 2. Amazon EKS cluster setup

Created an Amazon EKS cluster to run and manage the containerized website.

The EKS cluster provides the Kubernetes environment for application deployment and management.

![Amazon EKS Cluster](screenshots/03-eks-cluster.webp)

### 3. EKS worker nodes and scaling

Configured the worker-node environment to run Kubernetes workloads.

The worker nodes provide the compute capacity required to run application pods.

![EKS Worker Nodes](screenshots/05-eks-worker-nodes.webp)

Configured scaling for the worker-node infrastructure to support changing application workloads.

![EKS Autoscaling](screenshots/06-eks-autoscaling.webp)

### 4. GitHub source repository

Created a GitHub repository to store the Waso Strategy Website source code and deployment-related files.

The repository is used as the source for the Jenkins CI/CD pipeline.

![GitHub Repository](screenshots/01-website-homepage.webp)

### 5. Dockerfile configuration

Created a Dockerfile to package the static website into a Docker image.

The Docker image provides a consistent environment for deploying the website.

Example Dockerfile:

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 6. Docker Hub integration

Created a Docker Hub repository to store the application image.

Jenkins builds the Docker image and pushes it to Docker Hub after successful execution of the image-build stage.

![Docker Hub Repository](screenshots/12-dockerhub-image.webp)

### 7. Jenkins Controller and Agent configuration

Configured Jenkins Controller and Jenkins Agent to support distributed build execution.

- Jenkins Controller manages jobs and pipeline configuration.
- Jenkins Agent executes assigned build and deployment tasks.
- GitHub integration allows Jenkins to receive repository update notifications.

![Jenkins Dashboard](screenshots/10-jenkins-dashboard.webp)

### 8. Jenkins pipeline configuration

Created a Jenkins Pipeline job to automate the deployment process.

Configured the GitHub repository and webhook trigger so that code changes can initiate the pipeline.

The pipeline performs the following activities:

- Fetches source code from GitHub.
- Builds the Docker image.
- Tags the Docker image.
- Pushes the image to Docker Hub.
- Connects to Amazon EKS.
- Applies Kubernetes deployment and service configurations.

![Jenkins Pipeline](screenshots/11-jenkins-pipeline.webp)

### 9. Kubernetes deployment configuration

Created Kubernetes YAML manifests to deploy the website on Amazon EKS.

The deployment manifest defines the application container and desired number of replicas.

The service manifest exposes the application through a Kubernetes LoadBalancer Service.

Example deployment configuration:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: waso-deployment1

spec:
  replicas: 2

  selector:
    matchLabels:
      app: waso

  template:
    metadata:
      labels:
        app: waso

    spec:
      containers:
        - name: waso-container
          image: DOCKERHUB_USERNAME/REPOSITORY:latest
          ports:
            - containerPort: 80
```

Example service configuration:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: waso-service

spec:
  type: LoadBalancer

  selector:
    app: waso

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

![Kubernetes Deployment](screenshots/07-kubernetes-deployment.webp)

### 10. Kubernetes application verification

Verified the Kubernetes deployment and application pods using kubectl commands.

```bash
kubectl get nodes

kubectl get deployments

kubectl get pods

kubectl get services
```

The commands help verify worker-node status, deployment availability, running pods, and the LoadBalancer Service.

![Kubernetes Pods](screenshots/08-kubernetes-pods.webp)

![Kubernetes Service](screenshots/09-kubernetes-service.webp)

### 11. Application access through LoadBalancer DNS

Configured the Kubernetes LoadBalancer Service to expose the deployed website.

Retrieved the external LoadBalancer address using:

```bash
kubectl get svc
```

Copied the external DNS address and opened it in a browser to verify the deployed application.

![EKS LoadBalancer](screenshots/04-eks-load-balancer.webp)

## Deployed website

After successful CI/CD execution, the Waso Strategy Website was accessible through the LoadBalancer DNS address.

### Website homepage

![Waso Strategy Website Homepage](screenshots/01-website-homepage.webp)

### Deployed application

![Waso Strategy Website Deployed on EKS](screenshots/13-deployed-website.webp)

## Verification performed

- [x] EC2 instances launched for Jenkins infrastructure.
- [x] Jenkins Controller configured.
- [x] Jenkins Agent connected.
- [x] Amazon EKS cluster created.
- [x] EKS worker nodes configured.
- [x] Kubernetes deployment and service YAML files created.
- [x] GitHub repository configured.
- [x] GitHub webhook integration configured.
- [x] Dockerfile created for website containerization.
- [x] Docker image built successfully.
- [x] Docker image pushed to Docker Hub.
- [x] Jenkins pipeline configured for CI/CD.
- [x] Kubernetes deployment applied to Amazon EKS.
- [x] Application pods and services verified.
- [x] LoadBalancer DNS retrieved.
- [x] Website accessed through the LoadBalancer DNS address.

## How to add this README and screenshots to GitHub

1. Open your `EKS-Jenkins-DockerHub-Deployment` GitHub repository.
2. Upload the `README.md` file to the repository root.
3. Upload the complete `screenshots/` folder.
4. Verify that the architecture image and all screenshot filenames match the README links.
5. Commit and push the changes to your GitHub repository.
6. Open the repository homepage and verify that the architecture diagram, flowchart, and screenshots render correctly.

Your GitHub repository should look like this:

```text
EKS-Jenkins-DockerHub-Deployment/
│
├── css/
├── images/
├── js/
├── k8s/
│   ├── deployment.yml
│   └── service.yml
│
├── screenshots/
│   ├── 00-architecture.png
│   ├── 01-website-homepage.webp
│   ├── 02-ec2-instances.webp
│   ├── 03-eks-cluster.webp
│   ├── 04-eks-load-balancer.webp
│   ├── 05-eks-worker-nodes.webp
│   ├── 06-eks-autoscaling.webp
│   ├── 07-kubernetes-deployment.webp
│   ├── 08-kubernetes-pods.webp
│   ├── 09-kubernetes-service.webp
│   ├── 10-jenkins-dashboard.webp
│   ├── 11-jenkins-pipeline.webp
│   ├── 12-dockerhub-image.webp
│   └── 13-deployed-website.webp
│
├── index.html
├── Dockerfile
└── README.md
```

## Security notes

- Never commit AWS access keys, private SSH keys, passwords, or Jenkins credentials.
- Store Docker Hub credentials securely in Jenkins Credentials.
- Avoid hardcoding AWS IAM credentials in Jenkins pipeline scripts.
- Grant Jenkins IAM permissions according to the deployment requirements.
- Use appropriate EKS access entries and Kubernetes permissions.
- Avoid exposing sensitive infrastructure details in public repositories.
- Use secure credential management for GitHub, Docker Hub, and AWS integrations.

## Author

**Prashant Suryawanshi**

---

*This project demonstrates an automated CI/CD workflow for deploying a Dockerized website on Amazon EKS using GitHub, Jenkins, Docker Hub, and Kubernetes.*

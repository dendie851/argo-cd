# ArgoCD Tutorial with GitOps

## Background: Why Do We Need GitOps?

In traditional deployment practices, DevOps teams often face various problems: no clear audit trail (who deployed what and when?), configuration drift due to undocumented manual changes, difficulty rolling back when bugs occur in production, and configuration inconsistency between environments. GitOps comes as a solution by making Git the single source of truth for all infrastructure configurations. With ArgoCD, every change is recorded in Git, rollback becomes as easy as `git revert`, and the system automatically ensures the cluster state always matches what's defined in Git (self-healing). The result: faster, safer, and more reliable deployments.

---


## Table of Contents

- [ArgoCD Tutorial with GitOps](#argocd-tutorial-with-gitops)
  - [Background: Why Do We Need GitOps?](#background-why-do-we-need-gitops)
  - [Table of Contents](#table-of-contents)
  - [1. Introduction](#1-introduction)
    - [1.1 What is GitOps?](#11-what-is-gitops)
    - [1.2 What is ArgoCD?](#12-what-is-argocd)
    - [1.3 How ArgoCD Works](#13-how-argocd-works)
  - [2. Environment Preparation](#2-environment-preparation)
    - [2.1 System Requirements](#21-system-requirements)
    - [2.2 Docker Desktop Setup with Kubernetes](#22-docker-desktop-setup-with-kubernetes)
      - [Step 1: Open Docker Desktop Settings](#step-1-open-docker-desktop-settings)
      - [Step 2: Enable Kubernetes](#step-2-enable-kubernetes)
      - [Step 3: Verify Installation](#step-3-verify-installation)
      - [Step 4: Check Status in Terminal](#step-4-check-status-in-terminal)
      - [Step 5: Verify Cluster Info](#step-5-verify-cluster-info)
  - [3. ArgoCD Installation and Configuration](#3-argocd-installation-and-configuration)
    - [3.1 Kubernetes Cluster Management](#31-kubernetes-cluster-management)
      - [Viewing Cluster List](#viewing-cluster-list)
      - [Selecting Cluster](#selecting-cluster)
      - [Check Active Cluster](#check-active-cluster)
    - [3.2 ArgoCD Installation](#32-argocd-installation)
      - [Step 1: Creating ArgoCD Namespace](#step-1-creating-argocd-namespace)
      - [Step 2: Install ArgoCD](#step-2-install-argocd)
      - [Step 3: Verify Installation](#step-3-verify-installation-1)
    - [3.3 Accessing ArgoCD Dashboard](#33-accessing-argocd-dashboard)
      - [Step 1: Getting Admin Password](#step-1-getting-admin-password)
      - [Step 2: Port Forwarding](#step-2-port-forwarding)
      - [Step 3: Access Dashboard](#step-3-access-dashboard)
  - [4. Kubernetes Dashboard Setup](#4-kubernetes-dashboard-setup)
    - [4.1 Installing Kubernetes Dashboard](#41-installing-kubernetes-dashboard)
    - [4.2 Creating Admin User](#42-creating-admin-user)
      - [Step 1: Creating Service Account](#step-1-creating-service-account)
      - [Step 2: Creating Cluster Role Binding](#step-2-creating-cluster-role-binding)
      - [Step 3: Generate Token](#step-3-generate-token)
    - [4.3 Accessing Dashboard](#43-accessing-dashboard)
      - [Step 1: Run Proxy](#step-1-run-proxy)
      - [Step 2: Open Dashboard](#step-2-open-dashboard)
      - [Step 3: Explore Dashboard](#step-3-explore-dashboard)
  - [5. Deploying Applications with Manifests](#5-deploying-applications-with-manifests)
    - [5.1 Manual NGINX Deployment](#51-manual-nginx-deployment)
      - [Creating Manifest File](#creating-manifest-file)
      - [Apply Manifest](#apply-manifest)
    - [5.2 Deployment Verification](#52-deployment-verification)
      - [Check Pods](#check-pods)
      - [Check Services](#check-services)
      - [Verify in Docker Desktop](#verify-in-docker-desktop)
  - [6. Gitea Repository Setup](#6-gitea-repository-setup)
    - [6.1 Deploying Gitea with Docker Compose](#61-deploying-gitea-with-docker-compose)
      - [Creating docker-compose.yaml](#creating-docker-composeyaml)
      - [Deploy Gitea](#deploy-gitea)
    - [6.2 Repository Configuration](#62-repository-configuration)
      - [Step 1: Setup Gitea](#step-1-setup-gitea)
      - [Step 2: Create New Repository](#step-2-create-new-repository)
    - [6.3 Cloning and Pushing Manifests](#63-cloning-and-pushing-manifests)
      - [Step 1: Clone Repository](#step-1-clone-repository)
      - [Step 2: Create Folder Structure](#step-2-create-folder-structure)
      - [Step 3: Add Manifest](#step-3-add-manifest)
      - [Step 4: Push to Repository](#step-4-push-to-repository)
  - [7. Gitea ArgoCD Kubernetes Integration](#7-gitea-argocd-kubernetes-integration)
    - [7.1 Registering Repository](#71-registering-repository)
      - [Step 1: Open Repository Settings](#step-1-open-repository-settings)
      - [Step 2: Connection Configuration](#step-2-connection-configuration)
      - [Step 3: Verify Connection](#step-3-verify-connection)
    - [7.2 Creating ArgoCD Application](#72-creating-argocd-application)
      - [Step 1: Login to ArgoCD Dashboard](#step-1-login-to-argocd-dashboard)
      - [Step 2: Source Repository Configuration](#step-2-source-repository-configuration)
      - [Step 3: Kubernetes Destination Configuration](#step-3-kubernetes-destination-configuration)
      - [Step 4: Monitoring Deployment Workflow (Git → ArgoCD → Kubernetes → Browser)](#step-4-monitoring-deployment-workflow-git--argocd--kubernetes--browser)
    - [7.3 Testing GitOps Workflow](#73-testing-gitops-workflow)
      - [Step 1: Modify Manifest in Git](#step-1-modify-manifest-in-git)
      - [Step 2: ArgoCD Auto-Detect Changes](#step-2-argocd-auto-detect-changes)
      - [Step 3: Verification](#step-3-verification)
      - [Testing Self-Healing](#testing-self-healing)
  - [Conclusion](#conclusion)

---

## 1. Introduction

### 1.1 What is GitOps?

**GitOps** is a modern methodology for managing infrastructure and applications using Git as the single source of truth. With GitOps:

- **Declarative**: All infrastructure and application configurations are written as code (Infrastructure as Code)
- **Version Control**: Every change is recorded in Git with complete history
- **Automated Deployment**: The system automatically detects changes in the repository and deploys to the environment
- **Self-Healing**: If there are manual changes in the cluster, the system will automatically restore to the state defined in Git

**GitOps Benefits:**
- ✅ Clear audit trail for every change
- ✅ Easy rollback with Git revert
- ✅ Consistency between environments
- ✅ Better collaboration through Pull Requests
- ✅ Fast disaster recovery

### 1.2 What is ArgoCD?

**ArgoCD** is a Kubernetes-based GitOps tool that functions as a Continuous Delivery (CD) tool. ArgoCD:

- 🔄 Continuously monitors Git repositories
- 🎯 Compares desired state (in Git) with actual state (in Kubernetes)
- 🚀 Automatically syncs applications to the desired state
- 📊 Provides UI dashboard for monitoring and management
- 🔐 Supports various authentication and authorization methods

**ArgoCD Key Features:**
- Automated deployment and sync
- Support for Helm, Kustomize, and plain YAML
- Multi-cluster management
- SSO Integration
- RBAC (Role-Based Access Control)
- Webhook integration
- Health assessment
- Rollback capabilities

### 1.3 How ArgoCD Works

Here is the architecture and workflow of ArgoCD in GitOps implementation:

![ArgoCD Architecture](design/arsitekur.png)

**Architecture Explanation:**

1. **Source Code Repository (Gitea)**
   - Developers store Kubernetes manifests (YAML files) in Git repository
   - Gitea functions as a local Git server to store application configurations
   - Every change to manifests will be detected by ArgoCD

2. **Local DevOps Environment**
   - Developers push YAML manifests to Gitea repository
   - Manifests contain deployment, service, and other Kubernetes resource definitions

3. **Container Registry (Docker Hub)**
   - Stores Docker images to be deployed
   - ArgoCD will use images from this registry during deployment

4. **Kubernetes Environment**
   - **ArgoCD**: Runs as an application inside the Kubernetes cluster
   - **Automatic Deploy**: ArgoCD automatically detects changes in Git repository
   - **Kubernetes Cluster**: Deployment target for applications

**GitOps Workflow with ArgoCD:**

```
┌─────────────┐      ┌──────────────┐      ┌─────────────────┐
│   Devops    │─────▶│ Git (Gitea)  │◀────▶│     ArgoCD      │
└─────────────┘      └──────────────┘      └─────────────────┘
     Push                 Monitor                    │
   Manifest                                          │ Deploy
                                                     ▼
                                            ┌─────────────────┐
                                            │   Kubernetes    │
                                            │     Cluster     │
                                            └─────────────────┘
```

**Step-by-Step Process:**
1. Developer creates/modifies Kubernetes manifests (deployment.yaml, service.yaml, etc.)
2. Developer pushes changes to Git repository (Gitea)
3. ArgoCD detects changes in repository (auto-detection)
4. ArgoCD compares state in Git with state in Kubernetes
5. If there's a difference, ArgoCD automatically syncs (deploys) to Kubernetes
6. Kubernetes runs the application according to the new manifest
7. ArgoCD continuously monitors and ensures state remains consistent with Git (self-healing)

---

## 2. Environment Preparation

### 2.1 System Requirements

Before starting, make sure your system meets the following specifications:

**Hardware Requirements:**
- **RAM**: Minimum 8 GB (Recommended 16 GB)
- **Storage**: Minimum 5 GB free space for:
  - Initial image installation: ~1-2 GB
  - Runtime data & logs: ~500 MB - 1 GB
  - Safe total: 3-5 GB
- **CPU**: Minimum 4 cores

**Software Requirements:**
- Docker Desktop (latest version)
- Kubernetes enabled in Docker Desktop
- Git client
- Web browser (Chrome/Firefox/Edge)

**Storage Usage Estimate:**

Running Kubernetes on Docker Desktop does consume space, but usually what's most noticeable is RAM usage compared to SSD/hard disk storage.

- **Initial Installation (Images)**: When you first click Apply & Restart, Docker will download various system images (like kube-apiserver, etcd, coredns, etc.). This usually takes about **1 GB to 2 GB**.

- **Runtime Data & Logs**: Over time, Kubernetes will store logs and internal data. If just for learning (empty cluster), the addition is very small, maybe only about **500 MB - 1 GB**.

- **Safe Total**: Prepare about **3 GB to 5 GB** of free space on your Docker installation drive so the process runs smoothly without disk full issues.

### 2.2 Docker Desktop Setup with Kubernetes

#### Step 1: Open Docker Desktop Settings

![Docker Desktop Settings](ss/1-docker-setup-kubernetas.png)

Open Docker Desktop and click the **Settings** icon (gear icon) to enter the configuration menu.

#### Step 2: Enable Kubernetes

![Enable Kubernetes](ss/2-docker-setup-kubernetas.png)

1. Select **Kubernetes** menu in the left sidebar
2. Check **Enable Kubernetes** option
3. Select **Kubernetes** as default orchestrator
4. Click **Apply & Restart**

Docker Desktop will start downloading and installing Kubernetes components. This process takes a few minutes depending on internet speed.

#### Step 3: Verify Installation

![Kubernetes Running](ss/3-docker-setup-kubernetas.png)

After restart completes, you'll see a green indicator at the bottom of Docker Desktop indicating Kubernetes is running.

#### Step 4: Check Status in Terminal

![Kubernetes Status](ss/4-docker-setup-kubernetas.png)

Open terminal and run commands to verify Kubernetes is running properly.

#### Step 5: Verify Cluster Info

![Cluster Info](ss/5-docker-setup-kubernetas.png)

Use kubectl to view cluster information and ensure all components are running normally.

---

## 3. ArgoCD Installation and Configuration

### 3.1 Kubernetes Cluster Management

#### Viewing Cluster List

To view all available clusters:

```bash
kubectl config get-contexts
```

![Current Cluster](ss/9-docker-kubernetas-current-cluster.png)

This command displays a list of all Kubernetes contexts configured in your system.

#### Selecting Cluster

To switch to Docker Desktop cluster:

```bash
kubectl config use-context docker-desktop
```

#### Check Active Cluster

To verify the currently active cluster:

```bash
kubectl config current-context
```

Output will display `docker-desktop` if you're using Kubernetes from Docker Desktop.

### 3.2 ArgoCD Installation

#### Step 1: Creating ArgoCD Namespace

![Show Namespace](ss/7-docker-kubernetas-show-namespace.png)

First, view existing namespaces with the command:

```bash
kubectl get namespace
```

Then create a dedicated namespace for ArgoCD:

```bash
kubectl create namespace argocd
```

![Create Namespace and Install ArgoCD](ss/8-docker-kubernetas-create-name-space-install-argo-cd.png)

Namespace is Kubernetes' way of separating resources within a single cluster. By creating the `argocd` namespace, all ArgoCD components will be isolated from other applications.

#### Step 2: Install ArgoCD

Run the following command to install ArgoCD:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

![ArgoCD Installation](ss/6-docker-argo-cd-install.png)

This command will:
- Download the latest ArgoCD installation manifest
- Create all required resources (Deployments, Services, ConfigMaps, etc.)
- Deploy ArgoCD to the `argocd` namespace

The installation process takes a few minutes to download images and create pods.

#### Step 3: Verify Installation

![ArgoCD Running](ss/10-docker-kubernetas-argo-cd-running.png)

Check ArgoCD pods status to ensure all components are running:

```bash
kubectl get pods -n argocd
```

Wait until all pods show `Running` status and `Ready 1/1`.

### 3.3 Accessing ArgoCD Dashboard

#### Step 1: Getting Admin Password

To login to ArgoCD, you need to get the automatically generated default password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```

**Default Credentials:**
- Username: `admin`
- Password: (result from command above, example: `0y9vsTTFtWGqqgqw`)

> **💡 Tips**: Save this password in a secure place or change it immediately after first login.

#### Step 2: Port Forwarding

![Port Forwarding ArgoCD](ss/11-docker-kubernetas-argo-cd-openport.png)

ArgoCD server runs inside the cluster and is not directly accessible from outside. To access it, use port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

This command will:
- Open port 8080 on localhost
- Forward traffic to ArgoCD service on port 443
- Terminal will keep running (don't close it)

#### Step 3: Access Dashboard

![ArgoCD Dashboard Login](ss/12-argo-cd-dashboard.png)

Open browser and access:
```
http://127.0.0.1:8080
```

Login using the credentials obtained earlier.

![ArgoCD Dashboard](ss/12-argo-cd.png)

After successful login, you'll see the ArgoCD dashboard displaying:
- List of deployed applications
- Sync and health status
- Cluster information
- Menu for application management and settings

---

## 4. Kubernetes Dashboard Setup

Kubernetes Dashboard is a web-based UI for Kubernetes cluster management. This dashboard makes it easy to view resources, logs, and perform troubleshooting.

### 4.1 Installing Kubernetes Dashboard

Deploy Kubernetes Dashboard with the command:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```

![Kubernetes Dashboard](ss/13-kubernetas-gui.png)

This command will install all components needed to run Kubernetes Dashboard.

### 4.2 Creating Admin User

#### Step 1: Creating Service Account

![Create Admin User](ss/14-kubernetas-gui-create-admin.png)

Create a service account named `admin-user`:

```bash
kubectl create serviceaccount admin-user -n kubernetes-dashboard
```

Service account is an identity used by applications to interact with the Kubernetes API.

#### Step 2: Creating Cluster Role Binding

![Create Cluster Role Binding](ss/15-kubernetas-gui-create-cluster-role-binding.png)

Grant cluster-admin access to the service account:

```bash
kubectl create clusterrolebinding admin-user --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:admin-user
```

Cluster role binding gives full permission (cluster-admin) to the user to manage all resources in the cluster.

#### Step 3: Generate Token

Create a token to login to the dashboard:

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

The generated token will be in the form of a long JWT (JSON Web Token). Example:
```
eyJhbGciOiJSUzI1NiIsImtpZCI6IlNUQlo5TGhVc0xwZ3FhQnVTRE1zZjZheUFxRkZETWdPU0NBZDFmWlZBSDgifQ...
```

> **⚠️ Important**: This token is temporary. To create a new token, run the command above again.

### 4.3 Accessing Dashboard

#### Step 1: Run Proxy

![Kubectl Proxy](ss/16-kubernetas-gui-proxy.png)

Run kubectl proxy to open access to the dashboard:

```bash
kubectl proxy
```

![Proxy Running](ss/16-kubernetas-gui-proxy-2.png)

Output will display:
```
Starting to serve on 127.0.0.1:8001
```

#### Step 2: Open Dashboard

Access the dashboard through the following URL:
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

Select **Token** option and paste the token generated earlier.

#### Step 3: Explore Dashboard

![Kubernetes Dashboard - ArgoCD Pods](ss/16-kubernetas-gui-pod-argo-cd.png)

After login, you can:
- View all running pods (including ArgoCD pods)
- Monitor resource usage (CPU, Memory)
- View logs from pods
- Manage deployments, services, and other resources
- Troubleshoot issues

The dashboard displays all ArgoCD pods running in the `argocd` namespace, including:
- argocd-application-controller
- argocd-dex-server
- argocd-redis
- argocd-repo-server
- argocd-server

---

## 5. Deploying Applications with Manifests

Before using GitOps, let's try deploying an application manually to understand how Kubernetes manifests work.

### 5.1 Manual NGINX Deployment

#### Creating Manifest File

Create a file named `nginx-deployment.yaml` with the following content:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

#### Apply Manifest

![Apply NGINX Deployment](ss/17-kubernetas%20-apply-nginx.png)

Deploy NGINX to the cluster with the command:

```bash
kubectl apply -f nginx-deployment.yaml -n default
```

![Apply NGINX Output](ss/18-kubernetas%20-apply-nginx-2.png)

This command will:
- Create Deployment with 3 NGINX replicas
- Create Service to expose NGINX
- Deploy to `default` namespace

### 5.2 Deployment Verification

#### Check Pods

![NGINX Pods Running](ss/19-kubernetas%20-apply-nginx-3.png)

Verify that NGINX pods are running:

```bash
kubectl get pods -n default
```

You'll see 1 NGINX pod with `Running` status.

#### Check Services

![NGINX Service](ss/19-kubernetas%20-apply-nginx-4.png)

View the created service:

```bash
kubectl get svc -n default
```

The `nginx-service` will display EXTERNAL-IP for access from outside the cluster.

#### Verify in Docker Desktop

![Docker Containers](ss/20-docker-check-kontainer-kubernetas-running.png)

You can also see containers running in Docker Desktop. Each Kubernetes pod will appear as a container in Docker.

---

## 6. Gitea Repository Setup

Gitea is a lightweight and easy-to-use self-hosted Git service. We'll use Gitea as a repository to store Kubernetes manifests.

### 6.1 Deploying Gitea with Docker Compose

#### Creating docker-compose.yaml

Create a `docker-compose.yaml` file for Gitea:

```yaml
version: "3"

services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    volumes:
      - ./gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3001:3000"
      - "222:22"
```

#### Deploy Gitea

Run Gitea with Docker Compose:

```bash
docker-compose up -d
```

Access Gitea in browser:
```
http://localhost:3001
```

### 6.2 Repository Configuration

#### Step 1: Setup Gitea

![Gitea Setup](ss/21-repostiory-gittea.png)

When first accessing, Gitea will display the initial configuration page. Perform initial setup:
- Database: SQLite (default)
- Server Domain: localhost
- SSH Port: 222
- HTTP Port: 3001
- Create admin account

#### Step 2: Create New Repository

![Create Repository](ss/21-repostiory-gittea-2.png)

After login, create a new repository:
1. Click **+** button in the top right corner
2. Select **New Repository**
3. Fill in repository name: `my-gitops-infra`
4. Choose **Public** or **Private**
5. Click **Create Repository**

![Repository Created](ss/21-repostiory-gittea-3.png)

Repository successfully created and ready to store Kubernetes manifests.

### 6.3 Cloning and Pushing Manifests

#### Step 1: Clone Repository

![Clone Repository](ss/21-repostiory-gittea-cloning-4.png)

Clone repository to local:

```bash
git clone http://localhost:3001/dendie/my-gitops-infra.git
cd my-gitops-infra
```

#### Step 2: Create Folder Structure

![Repository Structure](ss/21-repostiory-gittea-cloning-5.png)

Create a folder to store application manifests:

```bash
mkdir nginx-app
cd nginx-app
```

#### Step 3: Add Manifest

Create a `deployment.yaml` file in the `nginx-app` folder:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

#### Step 4: Push to Repository

![Push to Gitea](ss/23-repostiory-gittea-cloning-6.png)

Commit and push manifest to Gitea:

```bash
git add .
git commit -m "Add nginx deployment manifest"
git push origin main
```

Kubernetes manifest is now stored in Git repository and ready to be deployed by ArgoCD.

---

## 7. Gitea ArgoCD Kubernetes Integration

Now we'll integrate ArgoCD with Gitea to implement GitOps workflow.

### 7.1 Registering Repository

#### Step 1: Open Repository Settings

![ArgoCD Settings](ss/24-argocd-to-repo-gitea.png)

In ArgoCD Dashboard:
1. Click **Settings** menu (gear icon)
2. Select **Repositories**
3. Click **+ CONNECT REPO** button

#### Step 2: Connection Configuration

![Connect Repository](ss/24-argocd-to-repo-gitea-2.png)

Fill in the repository connection form:

**Connection Method**: Via HTTPS

**Repository Details:**
- **Type**: git
- **Project**: default
- **Repository URL**: `http://host.docker.internal:3001/dendie/my-gitops-infra.git`
  
  > **💡 Tips**: Use `host.docker.internal` to access from container to localhost

- **Username**: (fill if repository is private)
- **Password**: (fill if repository is private)

Click **CONNECT**

#### Step 3: Verify Connection

![Repository Connected](ss/25-argocd-to-repo-gitea-succes-connect-3.png)

After successful connection, the repository will appear in the list with status:
- **Connection Status**: Successful (green)
- **Last Sync**: Last sync timestamp

ArgoCD can now read manifests from Gitea repository.

### 7.2 Creating ArgoCD Application

#### Step 1: Login to ArgoCD Dashboard

![ArgoCD Dashboard Login](ss/12-argo-cd-dashboard.png)

Before creating an application, make sure you're logged into ArgoCD Dashboard at `http://127.0.0.1:8080` using admin credentials.

![ArgoCD Dashboard](ss/12-argo-cd.png)

After successful login, you'll see the ArgoCD dashboard displaying:
- Application list (still empty if first time)
- **Applications** menu to create new application
- **Settings** menu for repository and cluster configuration

#### Step 2: Source Repository Configuration

![New Application](ss/26-argocd-to-repo-gitea-apps.png)

In ArgoCD Dashboard:
1. Click **Applications** menu
2. Click **+ NEW APP** button

The application configuration form will appear. We'll fill in the **Source** section first.

![Application Source Configuration](ss/27-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas.png)

**Source Configuration (Git Repository):**

In the **Source** section, fill in the following configuration:
- **Repository URL**: Select the Gitea repository registered earlier
  - URL: `http://host.docker.internal:3001/dendie/my-gitops-infra.git`
- **Revision**: `main` (or `master` according to default branch)
- **Path**: `nginx-app` (folder containing Kubernetes manifests)

ArgoCD will automatically detect YAML manifest files in the `nginx-app` folder containing:
- `deployment.yaml` - NGINX deployment definition
- `service.yaml` - Service definition to expose NGINX

**Also fill in General Settings:**
- **Application Name**: `nginx-belajar`
- **Project**: `default`
- **Sync Policy**: `Automatic`
  - ✅ Check **PRUNE RESOURCES** (delete resources not in Git)
  - ✅ Check **SELF HEAL** (auto-sync if manual changes occur)

#### Step 3: Kubernetes Destination Configuration

![Application Destination Configuration](ss/27-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas.png)

**Destination Configuration (Deployment Target):**

In the **Destination** section, specify which Kubernetes cluster will be the deployment target:

- **Cluster URL**: `https://kubernetes.default.svc` 
  - This is the local Kubernetes cluster running in Docker Desktop
- **Namespace**: `default`
  - Namespace in Kubernetes where the application will be deployed

After all configurations are filled:
1. Review all settings (Source and Destination)
2. Click **CREATE** button at the top

#### Step 4: Monitoring Deployment Workflow (Git → ArgoCD → Kubernetes → Browser)

![Application Created](ss/29-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-3.png)

**A. ArgoCD Reads from Git**

After clicking **CREATE**, ArgoCD will:
1. ✅ Read manifest from Gitea repository (`nginx-app/deployment.yaml`)
2. ✅ Parse YAML file to get deployment configuration
3. ✅ Compare with existing state in Kubernetes cluster

![Application Syncing](ss/30-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-4.png)

**B. ArgoCD Deploys to Kubernetes**

ArgoCD starts the synchronization process:
- **Status**: Syncing → Synced (ArgoCD is deploying to Kubernetes)
- **Health**: Progressing → Healthy (Application is being deployed and running)

Process that occurs:
1. ArgoCD sends manifest to Kubernetes API
2. Kubernetes creates Deployment with 3 NGINX replicas
3. Kubernetes creates Service to expose NGINX
4. Kubernetes creates Pods according to number of replicas

![Application Details](ss/31-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-4.png)

**C. Verification in ArgoCD Dashboard**

Click on the `nginx-belajar` application to view deployment details.

Dashboard will display:
- **Sync Status**: Synced (green) - Means state in Git matches state in Kubernetes
- **Health Status**: Healthy (green) - Means application is running well
- **Resources**: Visualization of all deployed resources:
  - 📦 **Deployment**: nginx-deployment
  - 🌐 **Service**: nginx-service  
  - 🔄 **ReplicaSet**: Manages pods
  - 🟢 **Pods**: 3 NGINX pods running
- **Resource Tree**: Hierarchy of relationships between resources

**D. Verification in Kubernetes**

Check pods running in Kubernetes:

```bash
kubectl get pods -n default
```

Output:
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m
nginx-deployment-xxxxxxxxx-xxxxx   1/1     Running   0          2m

```

Check service:

```bash
kubectl get svc -n default
```

Output will display `nginx-service` with EXTERNAL-IP (localhost for Docker Desktop).

**E. Access NGINX in Browser**

To access the deployed NGINX:

1. Get port from service:
```bash
kubectl get svc nginx-service -n default
```

2. If using LoadBalancer in Docker Desktop, access:
```
http://localhost:80
```

Or use port-forward:
```bash
kubectl port-forward svc/nginx-service -n default 8081:80
```

Then open browser:
```
http://localhost:8081
```

You'll see the **"Welcome to nginx!"** page indicating successful deployment.

**📊 Workflow Summary:**

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│   Git    │───▶│  ArgoCD  │───▶│Kubernetes│───▶│ Browser  │
│ (Gitea)  │    │          │    │          │    │  (NGINX) │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
   Manifest      Auto-Detect     Deploy Pods     Access App
   YAML Files    & Sync          & Services      via HTTP
```

**Complete Process:**
1. 📝 **Git (Gitea)**: Stores YAML manifest (deployment.yaml)
2. 🔄 **ArgoCD**: Reads manifest, compares state, and syncs
3. ☸️ **Kubernetes**: Runs NGINX pods according to manifest
4. 🌐 **Browser**: User can access the running NGINX application

### 7.3 Testing GitOps Workflow

#### Step 1: Modify Manifest in Git

![GitOps Test](ss/28-argocd-to-repo-gitea-apps-integrasi-manifest-kubernetas-2.png)

To test GitOps workflow, modify the manifest in repository:

```bash
cd my-gitops-infra/nginx-app
# Edit deployment.yaml, change replicas from 2 to 4
git add .
git commit -m "Scale nginx to 4 replicas"
git push origin main
```

#### Step 2: ArgoCD Auto-Detect Changes

Because sync policy is set to **Automatic**, ArgoCD will:
1. Detect changes in Git (within seconds)
2. Compare with state in cluster
3. Automatically sync changes
4. Scale pods from 3 to 5

#### Step 3: Verification

Check in ArgoCD Dashboard or kubectl:

```bash
kubectl get pods -n default
```

You'll see 5 NGINX pods running, according to the manifest in Git.

#### Testing Self-Healing

Try deleting a pod manually:

```bash
kubectl delete pod nginx-deployment-xxxxx -n default
```

ArgoCD will detect the difference and automatically create a new pod to ensure the number of replicas remains 5 (self-healing).

---

## Conclusion

Congratulations! You have successfully implemented GitOps workflow with ArgoCD. Here's what you've learned:

✅ **GitOps Fundamentals**
- GitOps concepts and benefits
- Git as single source of truth
- Automated deployment and self-healing

✅ **ArgoCD Setup**
- Installing ArgoCD in Kubernetes
- Dashboard configuration and access
- Application management through UI

✅ **Kubernetes Management**
- Setting up Kubernetes in Docker Desktop
- Deploying applications with manifests
- Monitoring with Kubernetes Dashboard

✅ **GitOps Implementation**
- Setting up Gitea as Git server
- Integrating ArgoCD with Git repository
- Automated sync and deployment
- Testing GitOps workflow

**Best Practices:**
- 📝 Always commit manifests to Git before deploying
- 🔄 Use automatic sync for development environment
- 🔒 Use manual sync for production
- 📊 Monitor health and sync status regularly
- 🏷️ Use Git tags for versioning
- 🔐 Implement RBAC for production environment

**Next Steps:**
- Explore Helm charts integration
- Implement multi-environment (dev, staging, prod)
- Setup notification webhooks
- Implement SSO authentication
- Explore multi-cluster management

---

**References:**
- [ArgoCD Official Documentation](https://argo-cd.readthedocs.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [GitOps Principles](https://opengitops.dev/)
- [Gitea Documentation](https://docs.gitea.io/)

---

*This tutorial was created based on hands-on practice with ArgoCD, Kubernetes, and Gitea. All screenshots are taken from actual implementation.*

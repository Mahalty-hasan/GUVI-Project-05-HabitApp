# GUVI Project 05 – Java Habit Tracker CI/CD & GitOps

A Java Spring Boot Habit Tracker application demonstrating an end-to-end DevOps CI/CD and GitOps workflow using Jenkins, Maven, SonarQube, Docker, Docker Hub, Helm, Kubernetes and Argo CD.

## Project Overview

This project automates the process of building, testing, analysing, containerising and deploying a Java application.

The CI pipeline is managed by Jenkins, while application deployment is managed through GitOps using Argo CD.

### Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
Jenkins CI Pipeline
   |
   +----> Maven Build & Tests
   |
   +----> SonarQube Analysis
   |          |
   |          v
   |      Quality Gate
   |
   +----> Docker Build
   |
   +----> Push Image to Docker Hub
   |
   +----> Update Helm Image Tag in GitHub
                  |
                  v
             Argo CD
                  |
                  v
             Kubernetes
                  |
                  v
          Habit Tracker App
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Application development |
| Spring Boot 3.3.4 | REST API and application framework |
| Maven | Build and dependency management |
| Jenkins | CI pipeline automation |
| SonarQube | Code quality and security analysis |
| JaCoCo | Test coverage reporting |
| Docker | Application containerisation |
| Docker Hub | Container image registry |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| Helm | Kubernetes package management |
| Argo CD | GitOps continuous delivery |
| GitHub | Source code and deployment configuration |

## Application Features

The Habit Tracker application provides:

- Create, update and delete habits.
- Activate and deactivate habits.
- Track daily and weekly habits.
- Mark habits as completed.
- Calculate current and longest streaks.
- View habit statistics.
- REST API and browser-based dashboard.

**Storage note:** The application uses an in-memory `ConcurrentHashMap`. Data is cleared when the application restarts. It does not currently use an external database.

## Repository Structure

```text
GUVI-Project-05-HabitApp/
├── src/
│   ├── main/
│   └── test/
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── evidence/
├── Dockerfile
├── Jenkinsfile
├── pom.xml
├── sonar-project.properties
└── README.md
```

## CI/CD Implementation

### 1. Source Code Management

The application source code and deployment configuration are maintained in GitHub.

Repository: https://github.com/Mahalty-hasan/GUVI-Project-05-HabitApp

### 2. Jenkins CI Pipeline

Jenkins retrieves the source code from GitHub and executes the pipeline defined in `Jenkinsfile`.

Pipeline stages:

1. Checkout source code.
2. Build application and run tests using Maven.
3. Perform SonarQube code analysis.
4. Wait for the SonarQube Quality Gate.
5. Build and push Docker images.
6. Update the Helm image tag in GitHub.

### 3. SonarQube Code Analysis

SonarQube analyses the Java source code for code quality and potential issues.

- Project name: Habit Tracker
- Project key: `habit-tracker`
- Build integration: Jenkins
- Quality Gate: Passed

### 4. Docker Containerisation

The application is packaged into a Docker image using the project Dockerfile.

Docker Hub repository:

https://hub.docker.com/r/mahaltyhasan/habit-tracker

Images are published using Jenkins build numbers and the `latest` tag.

Example:

```bash
docker pull mahaltyhasan/habit-tracker:5
```

The container runs as a non-root user.

### 5. Kubernetes Deployment Using Helm

The application is deployed to a local Minikube Kubernetes cluster using the Helm chart in the `helm/` directory.

The chart configures:

- Two application replicas.
- Kubernetes Deployment.
- ClusterIP Service.
- Container resource requests and limits.
- Liveness and readiness probes.
- Non-root container security settings.

Useful commands:

```bash
minikube start --profile project05 --driver=docker --subnet=192.168.58.0/24

kubectl create namespace habit-tracker

helm upgrade --install habit-tracker ./helm \
  --namespace habit-tracker
```

Check deployment:

```bash
kubectl get pods -n habit-tracker
kubectl get svc -n habit-tracker
kubectl get deployments -n habit-tracker
```

### 6. Argo CD GitOps Continuous Delivery

Argo CD monitors the GitHub repository and uses the Helm chart in the `helm/` directory as the desired deployment configuration.

The application is configured with:

- Automatic synchronization.
- Self-healing enabled.
- Prune resources enabled.
- Kubernetes destination namespace: `habit-tracker`.

When Jenkins pushes a new image tag to `helm/values.yaml`, Argo CD detects the Git change and reconciles the Kubernetes deployment automatically.

### 7. GitOps Rollback Verification

Rollback was tested by changing the Helm image tag in GitHub from version `5` to version `4`.

Argo CD detected the change and deployed version `4`.

The configuration was then restored to version `5`, and Argo CD successfully restored the application deployment.

This demonstrates Git-based rollback and recovery.

## Accessing the Application

For the local Minikube environment, forward the Kubernetes service port:

```bash
kubectl port-forward svc/habit-tracker 8080:8080 \
  -n habit-tracker
```

Open the application dashboard:

http://localhost:8080

API endpoint:

```bash
curl http://localhost:8080/api/habits
```

## Jenkins, SonarQube and Argo CD Access

When the respective services are running locally:

| Service | URL |
|---|---|
| Jenkins | http://localhost:8081 |
| SonarQube | http://localhost:9000 |
| Argo CD | https://localhost:8082 |

Argo CD can be accessed through:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8082:443
```

Use your configured credentials to log in. Never commit passwords, access tokens or Kubernetes secrets to GitHub.

## Evidence and Screenshots

Project implementation evidence is available in the `evidence/` directory.

| Screenshot | Description |
|---|---|
| `jenkins-first-success.png` | Initial Jenkins pipeline success |
| `jenkins-quality-gate-success.png` | Jenkins Quality Gate stage |
| `sonarqube-quality-gate.png` | SonarQube Quality Gate result |
| `dockerhub-images.png` | Published Docker Hub images |
| `habit-tracker-kubernetes-dashboard.png` | Running application dashboard |
| `kubernetes-pods-and-service.png` | Kubernetes pods and service |
| `kubernetes-api-health-check.png` | Application API response |
| `argocd-synced-healthy.png` | Argo CD Synced and Healthy |
| `gitops-automatic-deployment.png` | Automatic GitOps deployment |
| `kubernetes-rollout-success.png` | Successful Kubernetes rollout |
| `gitops-rollback-success.png` | GitOps rollback to version 4 |
| `final-deployment-restored-v5.png` | Final version 5 restoration |

## Important Notes

- This project uses Minikube for local Kubernetes deployment.
- Docker Desktop must be running for the local Docker-based environment.
- The Habit Tracker application currently uses in-memory storage.
- Jenkins credentials and tokens are stored securely in Jenkins Credentials.
- Docker Hub images are versioned using Jenkins build numbers.
- Argo CD handles Kubernetes deployment synchronization through GitOps.
- The project does not require AWS infrastructure for its current local implementation.

## Author

**Mahalty Hasan**

GitHub: https://github.com/Mahalty-hasan

Project: GUVI Project 05 – Java Application CI/CD Using Jenkins, Maven, SonarQube, Helm and Argo CDon't need to change.

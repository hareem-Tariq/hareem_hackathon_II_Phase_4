# Hackathon 2 — Phase 4: Todo Chatbot (Kubernetes Deployment)

An AI-powered Todo Chatbot application with a **FastAPI** backend, **Next.js** frontend, and full **Kubernetes** deployment manifests.

---

## Project Structure

```
├── backend/          # FastAPI + OpenAI Agents backend
│   ├── app/          # Application source code
│   ├── Dockerfile    # Backend container image
│   ├── requirements.txt
│   └── ...
├── frontend/         # Next.js 14 + React frontend
│   ├── app/          # Next.js App Router pages
│   ├── Dockerfile    # Frontend container image
│   ├── package.json
│   └── ...
├── k8s/              # Kubernetes deployment manifests
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── db-secret.yaml
│   └── openai-secret.yaml
└── README.md
```

---

## Tech Stack

| Layer     | Technology                          |
|-----------|-------------------------------------|
| Backend   | Python 3.11, FastAPI, SQLModel, OpenAI Agents SDK |
| Frontend  | Next.js 14, React 18, Tailwind CSS |
| Database  | PostgreSQL (Neon serverless)        |
| Container | Docker                              |
| Orchestration | Kubernetes (Minikube)           |

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- An **OpenAI API key**
- A **Neon PostgreSQL** database connection string

---

## Running with Kubernetes (Minikube)

### 1. Start Minikube

```bash
minikube start --driver=docker
```

### 2. Point Docker to Minikube's daemon

```bash
# On Linux/macOS:
eval $(minikube docker-env)

# On Windows PowerShell:
& minikube -p minikube docker-env --shell powershell | Invoke-Expression
```

### 3. Build Docker images inside Minikube

```bash
docker build -t todo-backend:latest ./backend
docker build -t todo-frontend:latest ./frontend
```

### 4. Configure Secrets

Edit the secret files in `k8s/` with your actual credentials **before** applying:

```bash
# k8s/db-secret.yaml      → replace DATABASE_URL with your Neon connection string
# k8s/openai-secret.yaml   → replace OPENAI_API_KEY with your OpenAI key
```

### 5. Apply Kubernetes manifests

```bash
kubectl apply -f k8s/db-secret.yaml
kubectl apply -f k8s/openai-secret.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/frontend-service.yaml
```

Or apply everything at once:

```bash
kubectl apply -f k8s/
```

### 6. Verify deployments

```bash
kubectl get pods
kubectl get services
```

Wait until all pods show `Running` status:

```
NAME                             READY   STATUS    RESTARTS   AGE
todo-backend-xxxxx-xxxxx         1/1     Running   0          30s
todo-frontend-xxxxx-xxxxx        1/1     Running   0          30s
```

### 7. Access the application

```bash
minikube service todo-frontend --url
```

This opens the Todo Chatbot in your browser at `http://<minikube-ip>:30080`.

---

## Running Locally (without Kubernetes)

### Backend

```bash
cd backend
pip install -r requirements.txt
# Set environment variables (copy .env.example to .env and fill in values)
cp .env.example .env
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend

```bash
cd frontend
npm install --legacy-peer-deps
# Set NEXT_PUBLIC_API_URL=http://localhost:8000 in .env.local
npm run dev
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable       | Description                        |
|----------------|------------------------------------|
| `DATABASE_URL` | PostgreSQL connection string       |
| `OPENAI_API_KEY` | OpenAI API key                   |
| `ENV`          | `development` or `production`      |
| `DEBUG`        | `true` or `false`                  |

### Frontend (`frontend/.env.local`)

| Variable                | Description                  |
|-------------------------|------------------------------|
| `NEXT_PUBLIC_API_URL`   | Backend API URL              |

---

## Useful kubectl Commands

```bash
# Check pod logs
kubectl logs -f deployment/todo-backend
kubectl logs -f deployment/todo-frontend

# Restart a deployment
kubectl rollout restart deployment/todo-backend

# Delete all resources
kubectl delete -f k8s/

# Stop Minikube
minikube stop
```

---

## Author

**Hareem Tariq** — Hackathon 2, Phase 4 Submission

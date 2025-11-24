# 🎬 CineList

Projeto desenvolvido para a disciplina de **Programação Web** com foco em **Cloud Native** e **GitOps**.

A aplicação permite cadastrar, listar, editar e excluir filmes que o usuário já assistiu ou deseja assistir.

## 📋 Pré-requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (para execução local via Docker Compose)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) (para deploy em Kubernetes)
- [Helm](https://helm.sh/docs/intro/install/) (para deploy via Helm charts)
- [Argo Rollouts CLI](https://argoproj.github.io/argo-rollouts/installation/#kubectl-plugin-installation) (opcional, para demonstrações BlueGreen/Canary)

## 🚀 Modo 1: Executar com Docker Compose (Desenvolvimento Local)

**Forma mais rápida** para rodar a aplicação completa (frontend + backend + banco).

### Passo 1: Clone o repositório
```bash
git clone https://github.com/deivisondelmiro/cinelist
cd cinelist
```

### Passo 2: Suba os containers
```bash
docker compose up --build -d
```

### Passo 3: Acesse a aplicação
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:4000/api/filmes
- **Banco de dados**: `localhost:5432` (PostgreSQL)

### Parar os containers
```bash
docker compose down
```

---

## ☸️ Modo 2: Deploy no Kubernetes (Produção / Cluster Local)

### Arquitetura
- **Helm Charts** separados para aplicação (`helm/app`) e banco de dados (`helm/postgres`)
- **GitOps** via ArgoCD
- **Deployments avançados**: BlueGreen (dev) e Canary (prod) com Argo Rollouts
- **CI/CD**: GitHub Actions constrói imagens e atualiza GitOps automaticamente

### Passo 1: Instalar Argo Rollouts (operador)
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argo-rollouts argo/argo-rollouts \
  --namespace argo-rollouts \
  --create-namespace \
  --set controller.securityContext.runAsNonRoot=false
```

Verificar instalação:
```bash
kubectl get pods -n argo-rollouts
kubectl get crd rollouts.argoproj.io
```

### Passo 2: Instalar o banco de dados (PostgreSQL com CloudNativePG)
```bash
# Instalar operador CloudNativePG (se ainda não tiver)
kubectl apply -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.20/releases/cnpg-1.20.0.yaml

# Instalar o chart do banco
helm install cinelist-postgres ./helm/postgres \
  --namespace cinelist-dev \
  --create-namespace
```

Verificar:
```bash
kubectl get pods -n cinelist-dev
kubectl get cluster -n cinelist-dev
```

### Passo 3: Instalar a aplicação (com BlueGreen em dev)
```bash
helm install cinelist-dev ./helm/app \
  -f ./helm/app/values-dev.yaml \
  --namespace cinelist-dev \
  --create-namespace
```

Verificar recursos:
```bash
kubectl get rollouts -n cinelist-dev
kubectl get svc -n cinelist-dev
kubectl get pods -n cinelist-dev
```

### Passo 4: Acessar a aplicação no Kubernetes
Port-forward dos serviços:
```bash
# Frontend
kubectl port-forward svc/cinelist-frontend-service 3000:3000 -n cinelist-dev

# Backend
kubectl port-forward svc/cinelist-backend-service 4000:4000 -n cinelist-dev
```

Acesse:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:4000/api/filmes

---

## 🔄 Demonstração BlueGreen e Canary (Argo Rollouts)

### BlueGreen (Ambiente Dev)
**Auto-promoção desabilitada** — requer promoção manual.

1. **Ver estado atual do rollout**:
```bash
kubectl argo rollouts get rollout cinelist-backend -n cinelist-dev
```

2. **Disparar nova versão (preview)**:
```bash
kubectl argo rollouts set image cinelist-backend \
  backend=ghcr.io/deivisondelmiro/cinelist-backend:latest \
  -n cinelist-dev
```

3. **Testar o preview**:
```bash
kubectl port-forward svc/cinelist-backend-preview-service 8080:4000 -n cinelist-dev
curl http://localhost:8080/health
```

4. **Promover manualmente** (quando estiver OK):
```bash
kubectl argo rollouts promote cinelist-backend -n cinelist-dev
```

5. **Ver histórico e rollback** (se necessário):
```bash
kubectl argo rollouts history cinelist-backend -n cinelist-dev
kubectl argo rollouts undo cinelist-backend -n cinelist-dev
```

### Canary (Ambiente Prod)
**Ajuste gradual de tráfego** — demonstra controle fino de rollout.

1. **Disparar nova versão**:
```bash
kubectl argo rollouts set image cinelist-backend \
  backend=ghcr.io/deivisondelmiro/cinelist-backend:v2.0.0 \
  -n cinelist-prod
```

2. **Ajustar peso do tráfego**:
```bash
# Enviar 10% do tráfego para o canary
kubectl argo rollouts set weight cinelist-backend --weight 10 -n cinelist-prod

# Aumentar para 50%
kubectl argo rollouts set weight cinelist-backend --weight 50 -n cinelist-prod
```

3. **Promover completamente** (quando estiver OK):
```bash
kubectl argo rollouts promote cinelist-backend -n cinelist-prod
```

4. **Monitorar progresso**:
```bash
kubectl argo rollouts get rollout cinelist-backend -n cinelist-prod --watch
```

---

## 🔧 GitOps com ArgoCD

### Estrutura de Repositórios
- **Repositório da aplicação** ([deivisondelmiro/cinelist](https://github.com/deivisondelmiro/cinelist)): código-fonte, Dockerfiles, Helm charts
- **Repositório GitOps** ([deivisondelmiro/argocd-gitops](https://github.com/deivisondelmiro/argocd-gitops)): manifests ArgoCD Applications

### CI/CD Automático
O workflow GitHub Actions (`.github/workflows/deploy.yml`) automaticamente:
1. Constrói imagens Docker para frontend e backend
2. Publica no GitHub Container Registry (ghcr.io) com tag única
3. Atualiza o repositório GitOps com a nova tag
4. ArgoCD detecta mudança e aplica (sync automático em dev)

---

## 📁 Estrutura do Projeto

```
.
├── backend/               # API Node.js + Express
├── frontend/              # Next.js
├── helm/
│   ├── app/              # Chart da aplicação (frontend + backend + migrations)
│   └── postgres/         # Chart do banco de dados (CloudNativePG)
├── argocd-apps/          # Manifests ArgoCD (argo-rollouts, etc)
├── k8s/                  # Manifests Kubernetes raw (legado)
├── docker-compose.yml    # Para desenvolvimento local
└── .github/workflows/    # CI/CD GitHub Actions
```

---

## 🛠️ Comandos Úteis

### Docker Compose
```bash
# Subir aplicação
docker compose up -d

# Ver logs
docker compose logs -f

# Parar
docker compose down

# Remover volumes
docker compose down -v
```

### Helm
```bash
# Listar releases
helm list -A

# Atualizar aplicação
helm upgrade cinelist-dev ./helm/app -f ./helm/app/values-dev.yaml -n cinelist-dev

# Desinstalar
helm uninstall cinelist-dev -n cinelist-dev

# Validar templates
helm template ./helm/app -f ./helm/app/values-dev.yaml
```

### Kubernetes
```bash
# Ver pods
kubectl get pods -n cinelist-dev

# Ver logs
kubectl logs -l app=cinelist-backend -n cinelist-dev --follow

# Ver eventos
kubectl get events -n cinelist-dev --sort-by=.metadata.creationTimestamp

# Port-forward
kubectl port-forward svc/cinelist-frontend-service 3000:3000 -n cinelist-dev
```

### Argo Rollouts
```bash
# Ver todos rollouts
kubectl get rollouts -A

# Dashboard (opcional)
kubectl argo rollouts dashboard

# Status
kubectl argo rollouts status cinelist-backend -n cinelist-dev

# Abort (cancelar rollout em andamento)
kubectl argo rollouts abort cinelist-backend -n cinelist-dev
```

---

## 🎓 Conceitos Implementados

- ✅ **Containers** (Docker + Docker Compose)
- ✅ **Orquestração** (Kubernetes)
- ✅ **Helm Charts** (templating e reutilização)
- ✅ **GitOps** (ArgoCD)
- ✅ **CI/CD** (GitHub Actions)
- ✅ **Deployments Avançados** (BlueGreen + Canary com Argo Rollouts)
- ✅ **Operadores** (CloudNativePG para PostgreSQL, Argo Rollouts)
- ✅ **Observabilidade** (logs, eventos, health checks)

---

## 📝 Licença

Este projeto foi desenvolvido para fins acadêmicos.

---

## 👥 Autores

- Deivison Delmiro ([deivisondelmiro](https://github.com/deivisondelmiro))
# GitOps with ArgoCD - Spring PetClinic 部署教學

本教學將引導您使用 GitOps 方法，透過 ArgoCD 將 Spring PetClinic 微服務應用程式部署到 Kubernetes。

## 目錄

- [架構概覽](#架構概覽)
- [環境需求](#環境需求)
- [快速開始](#快速開始)
- [詳細步驟](#詳細步驟)
  - [1. 建立 Kind Cluster](#1-建立-kind-cluster)
  - [2. 安裝 ArgoCD](#2-安裝-argocd)
  - [3. 存取 ArgoCD UI](#3-存取-argocd-ui)
  - [4. 建置應用程式映像檔](#4-建置應用程式映像檔)
  - [5. 部署 PetClinic 應用程式](#5-部署-petclinic-應用程式)
  - [6. 驗證部署](#6-驗證部署)
- [專案結構](#專案結構)
- [常用指令](#常用指令)
- [疑難排解](#疑難排解)
- [清理環境](#清理環境)

## 架構概覽

```
┌─────────────────────────────────────────────────────────────────┐
│                      Kind Cluster (gitops-demo)                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                  Namespace: argocd                        │    │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │    │
│  │  │ ArgoCD      │  │ ArgoCD      │  │ ArgoCD      │       │    │
│  │  │ Server      │  │ Repo Server │  │ Application │       │    │
│  │  │             │  │             │  │ Controller  │       │    │
│  │  └─────────────┘  └─────────────┘  └─────────────┘       │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              │ GitOps Sync                       │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                  Namespace: petclinic                     │    │
│  │                                                           │    │
│  │  ┌───────────┐   ┌───────────┐   ┌───────────┐           │    │
│  │  │ API       │   │ Customers │   │ Visits    │           │    │
│  │  │ Gateway   │   │ Service   │   │ Service   │           │    │
│  │  │ :8080     │   │ :8081     │   │ :8082     │           │    │
│  │  └───────────┘   └───────────┘   └───────────┘           │    │
│  │                                                           │    │
│  │  ┌───────────┐   ┌───────────┐   ┌───────────┐           │    │
│  │  │ Vets      │   │ GenAI     │   │ MySQL     │           │    │
│  │  │ Service   │   │ Service   │   │ :3306     │           │    │
│  │  │ :8083     │   │ :8084     │   │           │           │    │
│  │  └───────────┘   └───────────┘   └───────────┘           │    │
│  │                                                           │    │
│  │  ┌───────────┐   ┌───────────┐   ┌───────────┐           │    │
│  │  │ Tracing   │   │Prometheus │   │ Grafana   │           │    │
│  │  │ (Zipkin)  │   │ :9090     │   │ :3000     │           │    │
│  │  │ :9411     │   │           │   │           │           │    │
│  │  └───────────┘   └───────────┘   └───────────┘           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 環境需求

- **Docker Desktop** - 用於執行容器
- **Kind** - Kubernetes in Docker
- **kubectl** - Kubernetes CLI 工具
- **Java 17+** 和 **Maven 3.8+** - 用於建置應用程式映像檔（可選）

### 安裝工具

```bash
# macOS 使用 Homebrew
brew install kind kubectl

# 驗證安裝
kind version
kubectl version --client
```

## 快速開始

```bash
# 1. 建立 Kind Cluster
kind create cluster --config kind-config.yaml

# 2. 安裝 ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. 等待 ArgoCD 就緒
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s

# 4. 部署 PetClinic 應用程式
kubectl apply -f argocd-petclinic-app.yaml

# 5. 取得 ArgoCD 密碼
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# 6. 開啟 ArgoCD UI (另一個終端機)
kubectl port-forward svc/argocd-server -n argocd 8080:443
# 然後訪問 https://localhost:8080
```

## 詳細步驟

### 1. 建立 Kind Cluster

Kind (Kubernetes in Docker) 可以讓您在本機快速建立 Kubernetes 叢集。

#### Kind 配置檔 (kind-config.yaml)

```yaml
# Kind cluster configuration for GitOps demo
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: gitops-demo
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      # HTTP port for Ingress (使用 8080 避免衝突)
      - containerPort: 80
        hostPort: 8080
        protocol: TCP
      # HTTPS port for Ingress (使用 8443 避免衝突)
      - containerPort: 443
        hostPort: 8443
        protocol: TCP
      # NodePort range for services
      - containerPort: 30000
        hostPort: 30000
        protocol: TCP
      - containerPort: 30001
        hostPort: 30001
        protocol: TCP
```

#### 建立 Cluster

```bash
# 建立叢集
kind create cluster --config kind-config.yaml

# 驗證叢集狀態
kubectl cluster-info --context kind-gitops-demo
kubectl get nodes

# 預期輸出：
# NAME                        STATUS   ROLES           AGE   VERSION
# gitops-demo-control-plane   Ready    control-plane   1m    v1.34.0
```

### 2. 安裝 ArgoCD

ArgoCD 是一個宣告式的 GitOps 持續交付工具。

```bash
# 建立 argocd namespace
kubectl create namespace argocd

# 安裝 ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 等待所有 ArgoCD 元件就緒
kubectl wait --for=condition=Available deployment --all -n argocd --timeout=300s

# 確認 ArgoCD pods 狀態
kubectl get pods -n argocd

# 預期輸出：
# NAME                                                READY   STATUS    RESTARTS   AGE
# argocd-application-controller-0                     1/1     Running   0          2m
# argocd-applicationset-controller-xxx                1/1     Running   0          2m
# argocd-dex-server-xxx                               1/1     Running   0          2m
# argocd-notifications-controller-xxx                 1/1     Running   0          2m
# argocd-redis-xxx                                    1/1     Running   0          2m
# argocd-repo-server-xxx                              1/1     Running   0          2m
# argocd-server-xxx                                   1/1     Running   0          2m
```

### 3. 存取 ArgoCD UI

#### 取得初始管理員密碼

```bash
# 取得 admin 密碼
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
```

#### 啟動 Port Forward

```bash
# 開啟 port forward（在另一個終端機執行）
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

#### 登入 ArgoCD

1. 開啟瀏覽器訪問: `https://localhost:8080`
2. 接受自簽憑證警告
3. 使用以下認證登入：
   - **Username**: `admin`
   - **Password**: (上一步取得的密碼)

### 4. 建置應用程式映像檔

> **注意**: Spring PetClinic 需要自行建置 Docker 映像檔。如果您只是要學習 ArgoCD，可以跳過此步驟，ArgoCD 仍會嘗試同步（只是 pods 會因為找不到映像檔而處於 ImagePullBackOff 狀態）。

#### Clone 專案並建置

```bash
# Clone PetClinic 專案
git clone https://github.com/ChunPingWang/spring-petclinic-on-k8s.git
cd spring-petclinic-on-k8s

# 建置各微服務的 Docker 映像檔
./mvnw clean spring-boot:build-image -pl spring-petclinic-customers-service -DskipTests
./mvnw clean spring-boot:build-image -pl spring-petclinic-vets-service -DskipTests
./mvnw clean spring-boot:build-image -pl spring-petclinic-visits-service -DskipTests
./mvnw clean spring-boot:build-image -pl spring-petclinic-api-gateway -DskipTests
./mvnw clean spring-boot:build-image -pl spring-petclinic-genai-service -DskipTests
```

#### 載入映像檔到 Kind

```bash
# 將映像檔載入 Kind cluster
kind load docker-image petclinic/customers-service:latest --name gitops-demo
kind load docker-image petclinic/vets-service:latest --name gitops-demo
kind load docker-image petclinic/visits-service:latest --name gitops-demo
kind load docker-image petclinic/api-gateway:latest --name gitops-demo
kind load docker-image petclinic/genai-service:latest --name gitops-demo
```

### 5. 部署 PetClinic 應用程式

使用 ArgoCD Application 資源來定義和部署 PetClinic。

#### ArgoCD Application 配置 (argocd-petclinic-app.yaml)

```yaml
# ArgoCD Application for Spring PetClinic
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: petclinic
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ChunPingWang/spring-petclinic-on-k8s.git
    targetRevision: HEAD
    path: k8s/overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: petclinic
  syncPolicy:
    automated:
      prune: true      # 自動刪除不再存在於 Git 的資源
      selfHeal: true   # 自動修復與 Git 不一致的資源
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
```

#### 部署應用程式

```bash
# 建立 petclinic namespace（可選，ArgoCD 會自動建立）
kubectl create namespace petclinic

# 套用 ArgoCD Application
kubectl apply -f argocd-petclinic-app.yaml

# 查看 Application 狀態
kubectl get application -n argocd

# 預期輸出：
# NAME        SYNC STATUS   HEALTH STATUS
# petclinic   Synced        Healthy
```

### 6. 驗證部署

#### 檢查 Application 狀態

```bash
# 查看 ArgoCD Application 詳細狀態
kubectl get application petclinic -n argocd -o yaml

# 查看 petclinic namespace 中的所有資源
kubectl get all -n petclinic
```

#### 檢查 Pods 狀態

```bash
kubectl get pods -n petclinic

# 預期輸出（映像檔已建置時）：
# NAME                                 READY   STATUS    RESTARTS   AGE
# api-gateway-xxx                      1/1     Running   0          5m
# customers-service-xxx                1/1     Running   0          5m
# genai-service-xxx                    1/1     Running   0          5m
# grafana-xxx                          1/1     Running   0          5m
# mysql-xxx                            1/1     Running   0          5m
# prometheus-xxx                       1/1     Running   0          5m
# tracing-server-xxx                   1/1     Running   0          5m
# vets-service-xxx                     1/1     Running   0          5m
# visits-service-xxx                   1/1     Running   0          5m
```

#### 測試應用程式

```bash
# Port forward API Gateway
kubectl port-forward svc/api-gateway -n petclinic 9080:8080

# 在另一個終端機測試
curl http://localhost:9080/api/vet/vets
```

## 專案結構

```
gitops-with-argocd/
├── README.md                    # 本教學文件
├── kind-config.yaml             # Kind 叢集配置
└── argocd-petclinic-app.yaml    # ArgoCD Application 定義
```

### Spring PetClinic 專案結構

```
spring-petclinic-on-k8s/
├── k8s/
│   ├── base/                    # 基本 Kubernetes 資源
│   │   ├── namespace.yaml
│   │   ├── configmap.yaml
│   │   └── secret.yaml
│   ├── services/                # 各微服務部署配置
│   │   ├── api-gateway/
│   │   ├── customers-service/
│   │   ├── vets-service/
│   │   ├── visits-service/
│   │   ├── genai-service/
│   │   ├── mysql/
│   │   └── tracing-server/
│   ├── monitoring/              # 監控元件
│   │   ├── prometheus/
│   │   └── grafana/
│   ├── ingress/                 # Ingress 配置
│   └── overlays/                # 環境特定配置
│       ├── dev/                 # 開發環境 (1 replica)
│       ├── staging/             # 測試環境 (2 replicas)
│       └── prod/                # 生產環境 (3 replicas)
```

## 常用指令

### ArgoCD 操作

```bash
# 查看所有 Applications
kubectl get applications -n argocd

# 查看 Application 詳細資訊
kubectl describe application petclinic -n argocd

# 手動觸發同步
kubectl patch application petclinic -n argocd --type merge -p '{"operation": {"initiatedBy": {"username": "admin"}, "sync": {}}}'

# 查看同步歷史
kubectl get application petclinic -n argocd -o jsonpath='{.status.history}' | jq

# 刪除 Application
kubectl delete application petclinic -n argocd
```

### Kubernetes 操作

```bash
# 查看 namespace
kubectl get namespaces

# 查看特定 namespace 的資源
kubectl get all -n petclinic

# 查看 pod logs
kubectl logs -f deployment/api-gateway -n petclinic

# 進入 pod 除錯
kubectl exec -it deployment/api-gateway -n petclinic -- /bin/sh

# Port forward 服務
kubectl port-forward svc/api-gateway -n petclinic 9080:8080
kubectl port-forward svc/grafana -n petclinic 3000:3000
kubectl port-forward svc/prometheus -n petclinic 9090:9090
```

### Kind 操作

```bash
# 列出所有 clusters
kind get clusters

# 查看 cluster 資訊
kind get nodes --name gitops-demo

# 載入映像檔到 cluster
kind load docker-image <image-name> --name gitops-demo

# 刪除 cluster
kind delete cluster --name gitops-demo
```

## 疑難排解

### Pod 處於 ImagePullBackOff 狀態

```bash
# 檢查 pod 事件
kubectl describe pod <pod-name> -n petclinic

# 原因：映像檔不存在於 Docker Hub
# 解決方案：建置映像檔並載入到 Kind
kind load docker-image petclinic/<service-name>:latest --name gitops-demo
```

### ArgoCD Application 同步失敗

```bash
# 查看同步狀態
kubectl get application petclinic -n argocd -o yaml | grep -A 20 "status:"

# 查看 ArgoCD controller logs
kubectl logs -f deployment/argocd-application-controller -n argocd
```

### 無法連接到 ArgoCD UI

```bash
# 確認 argocd-server 正在運行
kubectl get pods -n argocd | grep argocd-server

# 確認 port-forward 正在運行
kubectl port-forward svc/argocd-server -n argocd 8080:443

# 如果 8080 被佔用，使用其他端口
kubectl port-forward svc/argocd-server -n argocd 9443:443
```

### Kind Cluster 建立失敗

```bash
# 檢查 Docker 是否運行
docker info

# 檢查端口是否被佔用
lsof -i :8080
lsof -i :8443

# 修改 kind-config.yaml 使用其他端口
```

## 清理環境

```bash
# 刪除 ArgoCD Application（會同時刪除 petclinic 資源）
kubectl delete application petclinic -n argocd

# 或者只刪除 petclinic namespace
kubectl delete namespace petclinic

# 刪除 ArgoCD
kubectl delete namespace argocd

# 刪除整個 Kind cluster
kind delete cluster --name gitops-demo
```

## 參考資源

- [ArgoCD 官方文件](https://argo-cd.readthedocs.io/)
- [Kind 官方文件](https://kind.sigs.k8s.io/)
- [Spring PetClinic on K8s](https://github.com/ChunPingWang/spring-petclinic-on-k8s)
- [Kustomize 官方文件](https://kustomize.io/)

---

## 附錄：Namespace 分配說明

| Namespace | 用途 | 元件 |
|-----------|------|------|
| `argocd` | GitOps CD 工具 | ArgoCD Server, Application Controller, Repo Server, Redis, Dex |
| `petclinic` | 應用程式部署 | API Gateway, 微服務群, MySQL, Prometheus, Grafana, Zipkin |
| `kube-system` | Kubernetes 系統元件 | CoreDNS, kube-proxy, etc. |

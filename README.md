# 🔐 Kubernetes RBAC and Secure Access Lab

A hands-on lab demonstrating Role-Based Access Control (RBAC) in Kubernetes — covering namespace isolation, service accounts, roles, role bindings, and permission testing.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Lab Structure](#lab-structure)
- [Task 1: Environment Setup](#task-1-environment-setup)
- [Task 2: Namespaces and Applications](#task-2-namespaces-and-applications)
- [Task 3: RBAC Implementation](#task-3-rbac-implementation)
- [Task 4: Pods with Service Accounts](#task-4-pods-with-service-accounts)
- [Task 5: Permission Testing](#task-5-permission-testing)
- [Task 6: Advanced RBAC](#task-6-advanced-rbac)
- [Task 7: Auditing](#task-7-auditing)
- [Test Results](#test-results)
- [Cleanup](#cleanup)
- [Key Concepts](#key-concepts)

---

## 🧭 Overview

This lab demonstrates how to implement secure access control in a Kubernetes cluster using RBAC. We create three isolated environments (development, production, testing) and configure different levels of access for each team.

| Team | Namespace | Access Level |
|---|---|---|
| Dev Team | development | Full access (create, update, delete) |
| Prod Team | production | Limited (read + update only) |
| Readonly User | testing | Read-only across cluster |

---

## 🏗️ Architecture

```
Kubernetes Cluster
│
├── Namespace: development
│   ├── ServiceAccount: dev-team
│   ├── Role: dev-full-access
│   ├── RoleBinding: dev-team-binding
│   ├── Deployment: dev-app (2 replicas)
│   └── Pod: dev-pod
│
├── Namespace: production
│   ├── ServiceAccount: prod-team
│   ├── Role: prod-limited-access
│   ├── RoleBinding: prod-team-binding
│   ├── Deployment: prod-app (3 replicas)
│   └── Pod: prod-pod
│
├── Namespace: testing
│   ├── ServiceAccount: readonly-user
│   ├── Role: readonly-access
│   ├── RoleBinding: readonly-binding
│   └── Pod: readonly-pod
│
└── Cluster-wide
    ├── ClusterRole: cluster-viewer
    └── ClusterRoleBinding: cluster-viewer-binding
```

---

## ✅ Prerequisites

- Kubernetes cluster running (`kubectl cluster-info`)
- `kubectl` configured and connected
- Admin access to the cluster

```bash
# Verify cluster is ready
kubectl cluster-info
kubectl get nodes
kubectl get pods -n kube-system
```

---

## 📁 Lab Structure

```
rbac-lab/
├── manifests/
│   ├── dev-app.yaml
│   ├── prod-app.yaml
│   ├── dev-role.yaml
│   ├── prod-role.yaml
│   ├── readonly-role.yaml
│   ├── dev-rolebinding.yaml
│   ├── prod-rolebinding.yaml
│   ├── readonly-rolebinding.yaml
│   ├── cluster-viewer-role.yaml
│   ├── cluster-viewer-binding.yaml
│   ├── dev-pod.yaml
│   ├── prod-pod.yaml
│   ├── readonly-pod.yaml
│   └── network-policy.yaml
└── scripts/
    ├── test-permissions.sh
    ├── audit-permissions.sh
    ├── temporary-access.sh
    └── cleanup.sh
```

---

## Task 1: Environment Setup

```bash
mkdir ~/rbac-lab
cd ~/rbac-lab
mkdir manifests scripts
```

---

## Task 2: Namespaces and Applications

### Create Namespaces

```bash
kubectl create namespace development
kubectl create namespace production
kubectl create namespace testing
kubectl get namespaces
```

### Deploy Applications

```bash
kubectl apply -f manifests/dev-app.yaml   # 2 replicas in development
kubectl apply -f manifests/prod-app.yaml  # 3 replicas in production

kubectl get deployments -n development
kubectl get deployments -n production
```

---

## Task 3: RBAC Implementation

### Step 1 — Create Service Accounts

```bash
kubectl create serviceaccount dev-team -n development
kubectl create serviceaccount prod-team -n production
kubectl create serviceaccount readonly-user -n testing
```

### Step 2 — Create Roles

**Dev Role** — Full access to development namespace:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development
  name: dev-full-access
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

**Prod Role** — Limited access (no delete, no secrets):
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: prod-limited-access
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "update", "patch"]
```

**Readonly Role** — View only:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: testing
  name: readonly-access
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f manifests/dev-role.yaml
kubectl apply -f manifests/prod-role.yaml
kubectl apply -f manifests/readonly-role.yaml
```

### Step 3 — Create RoleBindings

```bash
kubectl apply -f manifests/dev-rolebinding.yaml
kubectl apply -f manifests/prod-rolebinding.yaml
kubectl apply -f manifests/readonly-rolebinding.yaml

kubectl get rolebindings -n development
kubectl get rolebindings -n production
kubectl get rolebindings -n testing
```

### Step 4 — ClusterRole for Cross-Namespace View

```bash
kubectl apply -f manifests/cluster-viewer-role.yaml
kubectl apply -f manifests/cluster-viewer-binding.yaml

kubectl get clusterroles | grep cluster-viewer
kubectl get clusterrolebindings | grep cluster-viewer
```

---

## Task 4: Pods with Service Accounts

```bash
kubectl apply -f manifests/dev-pod.yaml
kubectl apply -f manifests/prod-pod.yaml
kubectl apply -f manifests/readonly-pod.yaml

# Wait for pods to be ready
kubectl wait --for=condition=Ready pod/dev-pod -n development --timeout=60s
kubectl wait --for=condition=Ready pod/prod-pod -n production --timeout=60s
kubectl wait --for=condition=Ready pod/readonly-pod -n testing --timeout=60s

kubectl get pods -n development
kubectl get pods -n production
kubectl get pods -n testing
```

---

## Task 5: Permission Testing

### Dev Team Tests

```bash
# ✅ Should succeed — create ConfigMap
kubectl exec -it dev-pod -n development -- kubectl create configmap test-config --from-literal=key=value -n development

# ✅ Should succeed — list pods
kubectl exec -it dev-pod -n development -- kubectl get pods -n development

# ❌ Should fail — cross namespace access
kubectl exec -it dev-pod -n development -- kubectl get pods -n production
```

### Prod Team Tests

```bash
# ✅ Should succeed — list pods
kubectl exec -it prod-pod -n production -- kubectl get pods -n production

# ❌ Should fail — create secret not allowed
kubectl exec -it prod-pod -n production -- kubectl create secret generic test-secret --from-literal=password=secret123 -n production

# ❌ Should fail — delete not allowed
kubectl exec -it prod-pod -n production -- kubectl delete deployment prod-app -n production
```

### Readonly User Tests

```bash
# ✅ Should succeed — list namespaces (ClusterRole)
kubectl exec -it readonly-pod -n testing -- kubectl get namespaces

# ✅ Should succeed — list nodes (ClusterRole)
kubectl exec -it readonly-pod -n testing -- kubectl get nodes

# ❌ Should fail — create not allowed
kubectl exec -it readonly-pod -n testing -- kubectl run test-pod --image=nginx -n testing
```

---

## Task 6: Advanced RBAC

### Temporary Access Script

```bash
chmod +x scripts/temporary-access.sh
./scripts/temporary-access.sh
```

> Creates a temporary service account with admin access, waits 60 seconds, then automatically revokes it.

### Network Policy

```bash
kubectl apply -f manifests/network-policy.yaml
```

> Restricts ingress/egress traffic to only within the development namespace.

---

## Task 7: Auditing

### Quick Permission Check

```bash
kubectl auth can-i create pods \
  --as=system:serviceaccount:development:dev-team -n development

kubectl auth can-i delete deployments \
  --as=system:serviceaccount:production:prod-team -n production

kubectl auth can-i create secrets \
  --as=system:serviceaccount:testing:readonly-user -n testing

kubectl auth can-i get pods \
  --as=system:serviceaccount:development:dev-team -n production
```

### Full Audit Script

```bash
chmod +x scripts/audit-permissions.sh
./scripts/audit-permissions.sh
```

---

## 🧪 Test Results

| Test Case | Expected | Result |
|---|---|---|
| dev-team create pods in development | `yes` | ✅ yes |
| prod-team delete deployments in production | `no` | ✅ no |
| readonly-user create secrets in testing | `no` | ✅ no |
| dev-team get pods in production | `no` | ✅ no |

> All permissions working exactly as designed. Namespace isolation confirmed. ✅

---

## 🧹 Cleanup

```bash
chmod +x scripts/cleanup.sh
./scripts/cleanup.sh

# Verify cleanup
kubectl get namespaces | grep -E "development|production|testing"
kubectl get clusterrole cluster-viewer
kubectl get clusterrolebinding cluster-viewer-binding
```

---

## 📚 Key Concepts

| Concept | Description |
|---|---|
| **ServiceAccount** | Identity for processes running inside pods |
| **Role** | Set of permissions within a single namespace |
| **ClusterRole** | Set of permissions across the entire cluster |
| **RoleBinding** | Grants a Role to a ServiceAccount in a namespace |
| **ClusterRoleBinding** | Grants a ClusterRole to a ServiceAccount cluster-wide |
| **`kubectl auth can-i`** | Command to verify permissions without executing |

### Permission Verbs

| Verb | Action |
|---|---|
| `get`, `list`, `watch` | Read-only access |
| `create` | Create new resources |
| `update`, `patch` | Modify existing resources |
| `delete` | Remove resources |

---

## 👨‍💻 Author

Lab completed as part of Kubernetes hands-on learning journey.

> *"One wrong permission can expose your entire production environment. RBAC is your first line of defense."* 🛡️

---

![Kubernetes](https://img.shields.io/badge/Kubernetes-RBAC-blue?style=flat&logo=kubernetes)
![Security](https://img.shields.io/badge/Security-Access%20Control-green?style=flat&logo=shield)
![Lab](https://img.shields.io/badge/Type-Hands--On%20Lab-orange?style=flat)

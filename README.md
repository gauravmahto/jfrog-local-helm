# JFrog Artifactory OSS on Rancher Desktop (Ingress Setup) — Commands Only

This README assumes you **already have the YAML files**:
- `values.oss-clusterip.yaml`
- `svc+ingress-artifactory.yaml`

The setup uses Rancher Desktop’s k3s with Traefik Ingress. Access Artifactory at **http://artifactory.localtest.me** (resolves to 127.0.0.1). No port-forwarding required.

---

## 0) One‑time Prep

```sh
# Use Rancher Desktop context
kubectl config use-context rancher-desktop

# Clean previous runs (safe if none exist)
kubectl delete ns artifactory --ignore-not-found=true

# Verify Traefik is running
kubectl -n kube-system get pods -l app.kubernetes.io/name=traefik
```

---

## 1) Install (Fresh)

```sh
# Namespace (idempotent)
kubectl create namespace artifactory --dry-run=client -o yaml | kubectl apply -f -

# Generate keys once and reuse for upgrades
export MASTER_KEY=${MASTER_KEY:-$(openssl rand -hex 32)}
export JOIN_KEY=${JOIN_KEY:-$(openssl rand -hex 32)}

helm repo add jfrog https://charts.jfrog.io
helm repo update

helm upgrade --install artifactory-oss jfrog/artifactory-oss   -n artifactory   --set artifactory.masterKey="${MASTER_KEY}"   --set artifactory.joinKey="${JOIN_KEY}"   -f values.oss-clusterip.yaml

# Wait for pod readiness
kubectl -n artifactory get pods -w

# Apply Service + Ingress you already have
kubectl apply -f svc+ingress-artifactory.yaml

# Quick check
kubectl -n artifactory get svc,ingress
```

---

## 2) Access

- URL: **http://artifactory.localtest.me/**
- First login: `admin / password`
- After login:
  - Change admin password
  - Set **Base URL** to `http://artifactory.localtest.me`
- If the root is slow during warm-up, open: **http://artifactory.localtest.me/ui/**

---

## 3) Day‑2 Ops

### Upgrade / Reinstall (data preserved via PVCs)
```sh
helm upgrade --install artifactory-oss jfrog/artifactory-oss   -n artifactory   --set artifactory.masterKey="${MASTER_KEY}"   --set artifactory.joinKey="${JOIN_KEY}"   -f values.oss-clusterip.yaml
```

### Uninstall but keep data
```sh
helm uninstall artifactory-oss -n artifactory
# Later re-install with the same values file to reuse data
```

### Uninstall and wipe everything (including data)
```sh
helm uninstall artifactory-oss -n artifactory
kubectl delete ns artifactory
```

---

## 4) Health & Debug

```sh
# Overall status
kubectl -n artifactory get pods,svc,ingress,pvc

# Describe ingress routing
kubectl -n artifactory describe ingress artifactory-oss

# Logs (router + app)
kubectl -n artifactory logs artifactory-oss-0 -c router --tail=200
kubectl -n artifactory logs artifactory-oss-0 -c artifactory --tail=200

# Events on the pod (helpful for probe/readiness issues)
kubectl -n artifactory describe pod artifactory-oss-0 | sed -n '1,160p'
```

---

## 5) Common Gotchas

- **Wrong target port** in Ingress/Service → UI won’t load. Ensure Service targets **8082** (UI) and **8081** (API).
- **Base URL mismatch** → set Base URL to `http://artifactory.localtest.me` after first login.
- **Traefik missing** → verify Traefik pod; if absent, re-enable Kubernetes in Rancher Desktop.
- **PVC Pending** → confirm `local-path` storage class exists and is default: `kubectl get sc`.

---

## 6) Optional Next Steps (no YAML included here)

- Enable TLS in Traefik and add a `tls:` section to the Ingress.
- Add Groovy bootstrap scripts to auto-create common repos (Docker/Maven/npm).
- Switch to external PostgreSQL for persistent DB across cluster rebuilds.

---

**Done.** You now have a repeatable, Ingress-based Artifactory OSS setup with simple commands for install, upgrade, and debug.

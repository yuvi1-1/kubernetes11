# Kubernetes hands-on manifests

Kubernetes manifests I wrote while learning the core workload, networking, storage, scaling and RBAC objects. Everything runs on a local multi-node [kind](https://kind.sigs.k8s.io/) cluster.

## What's inside

| Folder | Objects | What it shows |
| --- | --- | --- |
| [`nginx/`](nginx) | Pod, ReplicaSet, Deployment, DaemonSet, Job, CronJob, Service, Ingress, PersistentVolume, PersistentVolumeClaim | Workload types, ClusterIP service exposed through an NGINX Ingress, hostPath storage, a CronJob that backs up a directory every minute |
| [`apache/`](apache) | Deployment, Service, HPA, VPA, ServiceAccount, Role, RoleBinding | CPU-based horizontal autoscaling (1 to 5 replicas), vertical autoscaling, namespace-scoped RBAC |
| [`mysql/`](mysql) | StatefulSet, headless Service, ConfigMap, Secret | A 3-replica MySQL 8 StatefulSet with per-pod 1Gi volumes from `volumeClaimTemplates` |
| [`dashboard/`](dashboard) | ServiceAccount, ClusterRoleBinding | Admin user for the Kubernetes Dashboard |

## Prerequisites

- Docker
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) and `kubectl`

## Setup

Create a cluster with one control plane and three workers (ports 80/443 mapped for the ingress):

```bash
kind create cluster --name k8s-lab --config nginx/kind-config.yaml
```

Add-ons some manifests depend on:

```bash
# Ingress controller, for nginx/ingress.yml
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml

# metrics-server, for the HPA in apache/hpa.yml
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

The VPA in `apache/vpa.yml` needs the [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) components installed.

## Usage

Apply a folder; the namespace goes first:

```bash
kubectl apply -f nginx/namespace.yml && kubectl apply -f nginx/
kubectl apply -f apache/namespace.yml && kubectl apply -f apache/
kubectl apply -f mysql/namespace.yml && kubectl apply -f mysql/
```

Check things:

```bash
kubectl get all -n nginx
curl http://localhost/            # served through the ingress
kubectl get hpa -n apache -w      # watch the autoscaler
kubectl get pods -n mysql -o wide # mysql-0, mysql-1, mysql-2
```

Clean up:

```bash
kind delete cluster --name k8s-lab
```

## Notes

- `mysql/secrets.yml` holds a demo password (`root`) as base64, which is encoding, not encryption. Fine for a local lab, not for a real cluster.
- `dashboard/dashboard-admin-user.yml` binds `cluster-admin`; only use it on a throwaway local cluster.

## License

[MIT](LICENSE)

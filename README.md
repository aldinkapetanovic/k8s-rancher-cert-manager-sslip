---
marp: false
---

# k8s-rancher-cert-manager-sslip

---

## cert-manager 

```sh
helm repo add jetstack https://charts.jetstack.io --force-update
```

```sh
helm install \
  cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.18.2 \
  --set crds.enabled=true
```
---

## k apply -f
* deploy
* svc
* issuer
* ing

---

## validatingwebhook

```sh
kubectl delete -A ValidatingWebhookConfiguration rke2-ingress-nginx-admission
```
---

## ingress (uncomment)

```yaml
# cert-manager.io/issuer: "letsencrypt-prod"
```
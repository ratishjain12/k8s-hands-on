# Debug challenge

Six broken setups, one for each area of this phase. Find the root cause using `kubectl` output only, fix the manifest, and confirm the fix works.

These manifests are intentionally broken. If you fix them in your own clone, don't commit the fixes back.

## Rules

1. Don't read the manifests first. Apply one, look at what the cluster says, and diagnose from there.
2. Spend 10 minutes before you ask for help or open the hints.
3. Fix the file, then re-apply. Don't patch the live objects with `kubectl edit`.
4. For each case, write an entry in `notes/03-networking/debug.md` with the symptom, the commands you ran, the root cause, and the fix.

## Setup

```bash
kubectl apply -f 00-namespace.yaml
```

This creates `debug-03` and `debug-03-data`. Apply the cases one at a time:

```bash
kubectl apply -f 01-service-port.yaml
```

Case 04 needs the ingress-nginx controller from exercise 4 and a port-forward to it.

## Cases

| File | Area | Symptom |
|---|---|---|
| `01-service-port.yaml` | Service ports | The Service has endpoints, but nothing answers on it |
| `02-readiness.yaml` | Endpoints and readiness | The Pods are `Running`, but the Service has no endpoints |
| `03-dns-namespace.yaml` | Cluster DNS | The client Pod keeps logging a lookup error |
| `04-ingress.yaml` | Ingress | `curl -H "Host: shop.local"` through the controller returns an error page |
| `05-netpol-dns.yaml` | NetworkPolicy | The client Pod can't reach a Service that is up and has endpoints |
| `06-nodeport.yaml` | Service types | `kubectl apply` is rejected |

To test from inside the cluster:

```bash
kubectl run tmp -n debug-03 --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://<name>
```

## Cleanup

```bash
kubectl delete namespace debug-03 debug-03-data
```

## Done when

All six work, and `notes/03-networking/debug.md` has an entry for each one with the commands that revealed the cause.

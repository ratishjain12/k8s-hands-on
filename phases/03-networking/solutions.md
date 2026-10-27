# Phase 03 solutions: debug challenge

**Spoilers.** Open this only after you have diagnosed each case in `labs/03-networking/broken/`, or after you have been stuck for a long time.

## 01-service-port

**Symptom:** `kubectl get endpoints web-01 -n debug-03` lists two addresses, but a request to the Service is refused.

**How to find it:** the endpoints end in `:8080`, but nginx listens on 80. Compare with `kubectl get svc web-01 -n debug-03 -o yaml`.

**Root cause:** the Service's `targetPort` is 8080, and the container listens on 80. Endpoints are built from the selector, so they exist whether or not anything listens on that port.

**Fix:** `targetPort: 80`, or remove it so it defaults to `port`.

## 02-readiness

**Symptom:** both Pods show `0/1 Running`, and `kubectl get endpoints api-02 -n debug-03` is empty.

**How to find it:** `kubectl describe pod` shows `Readiness probe failed: HTTP probe failed with statuscode: 404`.

**Root cause:** the readiness probe requests `/healthz`, and the stock nginx image has no such path. A Pod that isn't Ready is left out of the endpoints. It isn't restarted, which is why the status looks calm.

**Fix:** probe a path that exists (`/`), or serve `/healthz`.

## 03-dns-namespace

**Symptom:** `kubectl logs client-03 -n debug-03` repeats `wget: bad address 'backend'`.

**How to find it:** `kubectl get svc -A` shows `backend` in `debug-03-data`, not in `debug-03`.

**Root cause:** the short name `backend` expands with the Pod's own namespace (`backend.debug-03.svc.cluster.local`), where no such Service exists.

**Fix:** use `http://backend.debug-03-data` in the client's command.

## 04-ingress

**Symptom:** a request through the controller with `Host: shop.local` returns an error page from nginx.

**How to find it:** `kubectl describe ingress shop-04 -n debug-03` shows the backend as `shop-04:8080`. `kubectl get svc shop-04 -n debug-03` shows the Service port is 80.

**Root cause:** the Ingress backend names port 8080, but the Service exposes port 80. The controller has no matching backend port, so it can't route the request. The Ingress backend refers to the Service's `port`, not the container port.

**Fix:** `port.number: 80`.

## 05-netpol-dns

**Symptom:** `kubectl logs client-05 -n debug-03` shows `wget: bad address 'db-05'`, and the Service has endpoints.

**How to find it:** the error is a lookup failure, not a refused connection. `kubectl describe netpol -n debug-03` shows an egress policy selecting the client with a single allowed destination.

**Root cause:** the egress policy only allows traffic to `app=db-05` on port 80. Looking up the name needs UDP and TCP port 53 to CoreDNS in `kube-system`, which the policy doesn't allow.

**Fix:** add an egress rule for DNS:

```yaml
- to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
  ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
```

## 06-nodeport

**Symptom:** `kubectl apply` is rejected with `spec.ports[0].nodePort: Invalid value: 8080: provided port is not in the valid range. The range of valid ports is 30000-32767`. The Deployment in the same file was still created.

**Root cause:** `nodePort` has to be in the cluster's NodePort range, 30000-32767 by default. `port` is the Service's own port and has no such limit.

**Fix:** pick a port in the range, or omit `nodePort` and let the cluster choose.

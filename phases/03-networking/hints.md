# Phase 03 hints

Try for at least 10 minutes before opening a hint. Hints are ordered from nudge to near-answer.

## 0. Explore networking

1. `kubectl get endpoints -A` shows which Services have Pod IPs behind them. Look at the `kubernetes` Service in `default` and ask where its address comes from.
2. Static Pods like `kube-apiserver` use `hostNetwork: true`. Check with `kubectl get pod <name> -n kube-system -o yaml | grep hostNetwork`.
3. `kubectl get cm kube-proxy -n kube-system -o yaml` and look for `mode`.
4. `kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- cat /etc/resolv.conf`. Then `kubectl get svc -n kube-system` and compare the nameserver IP.

## 1. Service types

1. `kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- http://<svc>`. A ClusterIP is only routable inside the cluster.
2. `kubectl get pods -o wide` shows Pod IPs. Compare with `kubectl get endpoints <svc>`.
3. `kubectl explain service.spec.ports`. `targetPort` is the container's port, and it can be a port name.
4. NodePorts default to 30000-32767. On kind the node is the `learn-control-plane` container, so use `docker exec learn-control-plane curl -s localhost:<nodePort>`.
5. A LoadBalancer Service asks a cloud controller to create a load balancer. kind has no such controller, so nothing fills in `EXTERNAL-IP`.
6. `nslookup` on a headless Service returns the Pod IPs directly, not one virtual IP.
7. Without a selector, no controller manages the endpoints. You create an `Endpoints` object with the same name as the Service. This is how you point a Service at something outside the cluster.

## 2. Cluster DNS

1. `nslookup <svc>`, `nslookup <svc>.<ns>`, `nslookup <svc>.<ns>.svc.cluster.local`.
2. The short name expands with the first search domain, which is the Pod's own namespace.
3. From another namespace you need at least `<svc>.<ns>`.
4. Look for the `forward . /etc/resolv.conf` line in the Corefile.
5. With `ndots:5`, a name with fewer than 5 dots is tried against each search domain first. `example.com` has 1 dot, so expect several failed lookups before the real one. A trailing dot (`example.com.`) skips the search list.
6. A plain Service has one virtual IP and no per-Pod records. Per-Pod names come from a headless Service the StatefulSet's `serviceName` points at.

## 3. Endpoints and readiness

1. `kubectl get endpoints <svc>` shows `<none>`. The connection is refused or times out, depending on the setup.
2. A failing readiness probe removes the Pod from the endpoints but doesn't restart it. A failing liveness probe restarts it. Probes are covered fully in Phase 04.
3. Endpoint removal is asynchronous, so a few requests can hit a terminating Pod. This is why graceful shutdown and `preStop` hooks exist.
4. EndpointSlices split large endpoint lists into chunks so one change doesn't resend the whole list.

## 4. Ingress

1. For kind, apply the ingress-nginx manifest for kind from the ingress-nginx docs, then `kubectl wait` for the controller Pod to be Ready in the `ingress-nginx` namespace.
2. `kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80`, then `curl localhost:8080/a`. The controller needs `ingressClassName: nginx` on your Ingress. Mind `pathType` and the rewrite annotation if the backend doesn't serve under `/a`.
3. `curl -H "Host: a.local" localhost:8080/`.
4. The controller has a default backend that returns 404. A rule with a backend that has no ready endpoints returns 503.
5. `kubectl exec -n ingress-nginx <controller-pod> -- cat /etc/nginx/nginx.conf` and search for your host. `kubectl get ingressclass` lists the classes.
6. An Ingress is just routing rules stored in the API. The controller turns them into proxy config. Cloud clusters add an external load balancer in front of the controller.

## 5. NetworkPolicy

1. kind's default CNI, kindnet, enforces NetworkPolicy in recent versions through a built-in network policy controller. If your test shows traffic still passes, install a CNI that does (Calico or Cilium) by creating the cluster with `networking.disableDefaultCNI: true` in a kind config, and note the change in your notes.
2. A policy with an empty `podSelector` selects every Pod in the namespace. Listing `Ingress` under `policyTypes` with no `ingress` rules denies all ingress.
3. `kubectl explain networkpolicy.spec.ingress.from`. Match on `podSelector.matchLabels`.
4. In one `from` entry with both selectors, the two conditions are ANDed. Two separate entries are ORed. The indentation of a single `-` decides this.
5. DNS is traffic to CoreDNS in `kube-system` on UDP and TCP port 53. An egress policy must allow it, and namespaces have the automatic label `kubernetes.io/metadata.name`.
6. Policies are additive. The allowed traffic is the union of what every selecting policy allows.
7. NetworkPolicy is L3/L4 only. It doesn't encrypt traffic, doesn't inspect HTTP, and doesn't apply to host-network Pods the same way.

# Phase 03: Networking

## Goals

By the end you can:

- Explain how a request gets from a client Pod to a backend Pod through a Service.
- Choose between ClusterIP, NodePort, LoadBalancer, and headless Services, and say what each one exposes and to whom.
- Resolve any Service or Pod by its DNS name, and explain why a short name works in one namespace and not in another.
- Expose HTTP services through an Ingress, and explain the difference between an Ingress and an Ingress controller.
- Restrict Pod-to-Pod traffic with NetworkPolicy, and explain why a default-deny policy can break DNS.
- Debug "I can't reach my service" by walking the path: Pod, Endpoints, Service, DNS, Ingress, policy.

## Concepts

- **Pod network:** every Pod gets its own IP, and any Pod can reach any other Pod by IP. The CNI plugin makes this true.
- **Service:** a stable virtual IP and DNS name in front of a set of Pods. `kube-proxy` programs the node rules that implement it.
- **Endpoints and EndpointSlices:** the list of Pod IPs behind a Service. Built from the selector, and only from Pods that are Ready.
- **`port` and `targetPort`:** the port the Service listens on, and the port the container listens on.
- **Service types:** `ClusterIP` (inside the cluster), `NodePort` (a port on every node), `LoadBalancer` (an external load balancer from the cloud provider), headless (`clusterIP: None`, DNS only).
- **Cluster DNS:** CoreDNS answers `<service>.<namespace>.svc.cluster.local`. The Pod's `resolv.conf` search domains make short names work.
- **Ingress:** HTTP routing rules by host and path. It does nothing on its own.
- **Ingress controller:** the Pod that reads Ingress objects and proxies traffic (ingress-nginx here).
- **NetworkPolicy:** allow rules for Pod traffic, selected by labels. A Pod that no policy selects accepts everything. Once one selects it, only what a policy allows gets through. Enforcement is the CNI's job.

## Tools

- `kubectl get svc | endpoints | endpointslices | ingress | netpol`
- `kubectl port-forward`
- `kubectl exec` and a throwaway client Pod (`busybox`, or `nicolaka/netshoot` for `dig` and `curl`)
- `nslookup`, `wget`, `nc -zv` from inside the cluster
- `kubectl get events` and `kubectl describe` on the Service, the Ingress, and the controller's Pod logs

## Reading

- Kubernetes docs: Concepts > Services, Load Balancing, and Networking (Service, DNS for Services and Pods, Ingress, Ingress Controllers, Network Policies)
- `kubectl explain service.spec`, `kubectl explain ingress.spec.rules`, `kubectl explain networkpolicy.spec`

## Cluster notes

- The `learn` cluster from [setup](../../setup/README.md) is enough. Nothing in this phase needs a recreate unless exercise 5 tells you that your CNI doesn't enforce NetworkPolicy.
- LoadBalancer Services stay `Pending` on kind. Exercise 1 asks you to explain why.
- You reach the ingress controller with `kubectl port-forward`, so no kind port mappings are needed.

## Files

- [exercises.md](exercises.md): tasks and questions
- [hints.md](hints.md): open only when stuck
- [solutions.md](solutions.md): spoilers for the debug challenge

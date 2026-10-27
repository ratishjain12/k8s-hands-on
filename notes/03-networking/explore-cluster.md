# Exploring cluster networking

Exercise 0. No manifests, only `kubectl`.

## Services and endpoints

A Service has a stable virtual IP (the ClusterIP) and a port. Its **endpoints** are the real `PodIP:targetPort` addresses behind it. Kubernetes builds the list from the Pods that match the selector and are Ready.

```
NAMESPACE     NAME               CLUSTER-IP      ENDPOINTS
default       kubernetes         10.96.0.1       192.168.155.2:6443
default       nginx-service      10.96.163.160   10.244.0.7:80, 10.244.0.8:80, 10.244.0.9:80
default       headless-service   None            10.244.0.61:80, 10.244.0.63:80, 10.244.0.64:80
kube-system   kube-dns           10.96.0.10      CoreDNS Pods on 53 and 9153
staging       nginx-service      10.96.233.9     10.244.0.14:80, 10.244.0.15:80, 10.244.0.16:80
```

- The ClusterIP is an IP, not a port. The Service `port` is separate, and `targetPort` is the container's port.
- `kubernetes` has the node IP as its endpoint, because the API server runs on the host network.
- Two Services can share a name in different namespaces (`nginx-service`). They get different ClusterIPs.
- A headless Service (`clusterIP: None`) has no virtual IP. DNS returns the Pod IPs directly.
- `kubectl get endpoints` prints a deprecation warning. EndpointSlice is the newer object.

## kube-system Pods and their IPs

```
coredns-...                  10.244.0.2 / 10.244.0.4   hostNetwork: no
etcd                         192.168.155.2             hostNetwork: true
kube-apiserver               192.168.155.2             hostNetwork: true
kube-controller-manager      192.168.155.2             hostNetwork: true
kube-scheduler               192.168.155.2             hostNetwork: true
kube-proxy                   192.168.155.2             hostNetwork: true
kindnet                      192.168.155.2             hostNetwork: true
```

Only CoreDNS gets an address from the Pod network. Everything else shares the node's network. The control plane has to run before Pod networking exists, and `kube-proxy` and `kindnet` are what set that networking up on the node, so they can't depend on it.

## kube-proxy mode

`kubectl get cm kube-proxy -n kube-system -o yaml` shows `mode: iptables`.

In this mode `kube-proxy` writes iptables rules on the node. They match a Service ClusterIP and port, then pick one endpoint Pod IP at random and rewrite the destination. Nothing listens on the ClusterIP.

```bash
docker exec learn-control-plane iptables -t nat -S | grep nginx-service
```

## Pod DNS settings

`/etc/resolv.conf` in a Pod:

```
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

- `nameserver` is the `kube-dns` Service ClusterIP. The Pods behind it are CoreDNS.
- `search` is why a short name like `nginx-service` works. It's tried as `nginx-service.default.svc.cluster.local` first, using the Pod's own namespace.
- `ndots:5` means a name with fewer than 5 dots is tried against each search domain before it's tried as is. An external name like `example.com` triggers extra lookups first.

## Request path

Client Pod asks CoreDNS for the name, gets the ClusterIP, `kube-proxy` rules pick an endpoint, and the packet goes to that Pod.

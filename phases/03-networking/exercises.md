# Phase 03 exercises

Write every manifest by hand in `labs/03-networking/<exercise>/`. For each exercise, write your prediction down before running anything. Put your notes in `notes/03-networking/`.

## 0. Explore networking in your cluster

1. Run `kubectl get svc -A` and `kubectl get endpoints -A`. Which Service has endpoints, and what are they?
2. Run `kubectl get pods -n kube-system -o wide`. Which components use the node's IP, and which have their own Pod IP? Why?
3. Check the `kube-proxy` ConfigMap. Which mode is it running in?
4. Start a throwaway Pod and read its `/etc/resolv.conf`. What is the nameserver address, and which Service owns it? What are the `search` domains and the `ndots` value?

## 1. Service types

1. Write a Deployment of 3 nginx replicas and a ClusterIP Service in front of it. Reach it with `curl` from a throwaway Pod, by Service name. Then try from your laptop. **Predict:** which of the two works?
2. Run `kubectl get endpoints <svc> -o yaml`. How do the addresses relate to `kubectl get pods -o wide`? Scale the Deployment to 5, then to 1, and watch the endpoints change.
3. Make the Service's `port` differ from the container's port (for example Service 8080, container 80). Which field makes that work? What breaks if you get it wrong?
4. Change the Service to NodePort. Which port did you get, and in what range? On kind, the node is a Docker container. Reach the NodePort from inside it with `docker exec learn-control-plane curl ...`. Why doesn't `localhost:<nodePort>` work from your laptop?
5. Change the Service to LoadBalancer. **Predict:** what is `EXTERNAL-IP`? Verify, and explain why. Who is supposed to fill it in?
6. Create a headless Service for the same Pods. What does `nslookup` return for it, compared with the ClusterIP one?
7. Write a Service with no selector, and an Endpoints object you write by hand that points at a Pod IP. Reach it by Service name. When would you use this?

## 2. Cluster DNS

1. From a throwaway Pod, resolve your Service by its short name, by `<svc>.<ns>`, and by its full name `<svc>.<ns>.svc.cluster.local`. Which forms work?
2. Create a second namespace with a Service of the same name. Resolve the short name from each namespace. What does each one return?
3. Reach a Service in another namespace from a Pod. Which name forms work, and which don't?
4. Read the CoreDNS ConfigMap (`kubectl get cm coredns -n kube-system -o yaml`). Where does it forward names that aren't in the cluster?
5. Look up an external name such as `example.com` from a Pod, with `strace`-style thinking: how many queries do you expect because of `ndots:5`? Check the CoreDNS logs if you can enable them.
6. Revisit Phase 02: resolve `<pod>.<headless-svc>.<ns>.svc.cluster.local` for a StatefulSet Pod. Why does a plain Service give no per-Pod name?

## 3. Endpoints and readiness

1. Break a Service on purpose by changing its selector by one letter. What do `get svc` and `get endpoints` show? Does `curl` fail fast or hang?
2. Add a readiness probe that fails on one replica (for example, probe a path that only exists on some Pods). **Predict:** what happens to that Pod's membership in the endpoints? Does the Pod restart?
3. Delete a Pod behind a Service while running `curl` in a loop. How many requests fail, and what does this tell you about how endpoints update?
4. Compare `kubectl get endpoints` with `kubectl get endpointslices`. Which one is the newer object, and why does it exist?

## 4. Ingress

1. Install ingress-nginx for kind (see the hints). What did it create? Which Pod is the controller, and which Service fronts it?
2. Write two Deployments and ClusterIP Services (`app-a`, `app-b`). Write one Ingress that routes `/a` to the first and `/b` to the second. Reach it with `kubectl port-forward` to the controller, and `curl`.
3. Change to host-based routing: `a.local` and `b.local`. Test with `curl -H "Host: a.local"`, without touching `/etc/hosts`.
4. **Predict:** what does the controller return for a path no rule matches? For a rule whose backend Service has no endpoints? Verify both, and compare the status codes.
5. Look at the controller's generated config inside its Pod. Where do your rules show up? What is the `ingressClassName` field for, and what happens if you leave it out?
6. In your own words: what is the difference between an Ingress and an Ingress controller, and what would you need in a cloud cluster that you don't need here?

## 5. NetworkPolicy

1. First check enforcement. Create a server Pod with a Service, a client that can reach it, then apply a policy that denies all ingress to the server. If the client can still connect, your CNI doesn't enforce policy. See the hints before going further.
2. In a namespace with a server (`app=db`) and two clients (`role=api` and `role=other`), write a default-deny ingress policy. **Predict:** what can reach the server now? Verify.
3. Add a policy that allows ingress to `app=db` only from Pods labeled `role=api`. Test both clients.
4. Allow ingress only from a specific namespace using `namespaceSelector`. Then combine `namespaceSelector` and `podSelector` in one `from` entry, and again as two separate entries. What is the difference?
5. Add a default-deny **egress** policy to the client namespace. **Predict:** can a client still resolve DNS names? Verify, then fix it with the smallest rule you can.
6. Policies are additive. Apply two policies that select the same Pod. How is the result combined?
7. In your own words: what does NetworkPolicy not protect against?

## 6. Debug challenge

Broken manifests are provided in `labs/03-networking/broken/`. Fix each one using only `kubectl` output, and log the root cause in `notes/03-networking/debug.md`.

## Done when

- You can write a Service, an Ingress, and a NetworkPolicy from memory.
- You can say what `port`, `targetPort`, `nodePort`, and a container's `containerPort` each mean, and which one is only documentation.
- You can trace a request from a client Pod to a backend Pod and name every object and component on the way.
- You can explain why a default-deny egress policy breaks DNS and how to allow it.
- Your `notes/03-networking/` has a note for each object you worked with, and `debug.md` has an entry for every broken case.

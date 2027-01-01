# K8s Preview  - Pods and Workload Patterns
Learn Pod lifecycle, debugging, multi-container patterns, resource settings, probes, and declarative Pod workflows.
## Lab Summary
- Difficulty: beginner
- Estimated time: 45 minutes
- Tasks: 30
- Validation checks: 0
- Interview questions: 5
- Topic: kubernetes
- Skill Hubs: hub06-container-k8s-basics, hub07-k8-interview

---

## Theory Notes

A Pod is the smallest deployable workload unit in Kubernetes.

This lab builds on basic Pod creation and shows how Pods behave in real clusters. You will create Pods declaratively and imperatively, inspect lifecycle state, read logs, execute commands, test shared networking and storage, configure resource requests and limits, and add health probes.

Pods are intentionally ephemeral. They can be deleted, rescheduled, or replaced. For production workloads, Pods are usually managed by controllers such as Deployments, StatefulSets, Jobs, or DaemonSets.
---
In this lab you will learn:

- how to create Pods from YAML
- how to inspect Pod lifecycle and events
- how to read logs and run commands inside containers
- how containers in one Pod share networking and volumes
- why declarative manifests are preferred for repeatable work
- how resource requests, limits, readiness probes, and liveness probes shape Pod behavior
---
Pod fundamentals:

A Pod wraps one or more containers and gives them a shared execution context.

Containers in the same Pod:

- run on the same Kubernetes node
- share the same Pod IP address
- can communicate over localhost
- can share volumes declared in spec.volumes
- are created and deleted as part of the same Pod lifecycle

Most Pods contain one main application container. Multi-container Pods are useful only when containers are tightly coupled and need to share networking, storage, or lifecycle.
---
Pod lifecycle:

Pods move through lifecycle phases such as Pending, Running, Succeeded, Failed, and Unknown.

The phase is a high-level summary. For troubleshooting, also inspect:

- container states
- Pod conditions
- events
- image pull status
- readiness status

kubectl get gives a quick summary. kubectl describe provides more detail and includes recent events.
---
Pod debugging:

Common Pod debugging commands include:

- kubectl get pods
- kubectl describe pod 
- kubectl logs 
- kubectl logs  -c 
- kubectl exec  -- 
- kubectl get events --sort-by=.metadata.creationTimestamp

Logs show application output. Events show Kubernetes actions and warnings.
---
Multi-container patterns:

Multi-container Pods support patterns such as sidecars, adapters, and ambassadors.

A sidecar is a helper container that runs alongside the main application container. Examples include log collectors, proxies, or file sync helpers.

Use multi-container Pods when the containers are tightly coupled. Use separate Pods when components can scale, deploy, or fail independently.

Declarative versus imperative workflows:

Imperative commands tell Kubernetes what to do right now.

Declarative manifests describe the desired state in YAML or JSON. Kubernetes stores that desired state and controllers work to reconcile the actual cluster state toward it.

Declarative manifests are easier to review, version, share, automate, and reuse across environments.
---
Pod configuration:

Pod configuration is mostly immutable after creation. Many changes require deleting and recreating the Pod.

Resource requests describe the minimum CPU and memory the scheduler should reserve. Resource limits describe the maximum CPU and memory a container can use.

Readiness probes decide whether a container should receive traffic. Liveness probes decide whether a container should be restarted.

---

## Task Checklist

- [ ] Check Cluster Information
- [ ] Verify Cluster Nodes
- [ ] Create Your First Pod from YAML
- [ ] Check Pod Status
- [ ] Check First Pod Readiness
- [ ] Examine Pod Details
- [ ] Compare Original YAML with Stored YAML
- [ ] Read Pod Logs
- [ ] Limit Log Output
- [ ] Execute a Command in the Pod
- [ ] Check Container Environment
- [ ] Test the Pod Web Server
- [ ] Clean Up the First Pod
- [ ] Create a Multi-Container Pod
- [ ] Check Multi-Container Pod Readiness
- [ ] Test Localhost Communication
- [ ] Check Shared Volume Data
- [ ] Clean Up the Multi-Container Pod
- [ ] Create a Pod Imperatively
- [ ] Export the Imperative Pod as YAML
- [ ] Delete the Imperative Pod
- [ ] Create a Pod Manifest File
- [ ] Apply the Pod Manifest
- [ ] Add Resource Requests and Limits
- [ ] Re-apply the Updated Manifest
- [ ] Recreate the Resource Pod
- [ ] Check Resource Configuration
- [ ] Create a Pod with Health Probes
- [ ] Inspect Recent Events
- [ ] Clean Up Lab Resources

---

## Interview Questions

### 1. Why does Kubernetes use Pods instead of managing containers directly?

Pods provide a higher-level abstraction that supports shared networking and storage, multi-container patterns, scheduling as one unit, and a stable Kubernetes workload model.

### 2. What happens to the IP address when a Pod is replaced?

A replacement Pod usually receives a new IP address. Services provide stable network endpoints over changing Pod IPs.

### 3. How do you handle persistent data for ephemeral Pods?

Use PersistentVolumes and PersistentVolumeClaims so data exists outside the Pod lifecycle.

### 4. What is the difference between liveness and readiness probes?

Liveness probes decide when to restart a container. Readiness probes decide when a container should receive traffic.

### 5. When would you use a multi-container Pod instead of separate Pods?

Use a multi-container Pod when containers are tightly coupled and must share network, storage, and lifecycle. Use separate Pods when components should scale or fail independently.

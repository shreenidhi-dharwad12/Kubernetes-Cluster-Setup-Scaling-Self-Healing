# Kubernetes Cluster Setup, Deployment, Scaling & Self-Healing Using Kind

## 1. Project Overview

This experiment documents the setup and inspection of a local multi-node Kubernetes cluster using **Kind (Kubernetes IN Docker)** on Windows. The cluster contains one Control Plane node and two Worker nodes.

The practical evidence in this repository shows the cluster overview, node status, resource allocation, workload inspection and final cluster verification. The NGINX deployment, scaling and self-healing commands are included as the reproducible procedure for completing those stages.

> **Evidence note:** The five screenshots embedded below document the three-node cluster and the workloads visible in the submitted run. The final screenshot shows `catalog-deployment` (3/3) and `frontend-deployment` (1/1), not an NGINX Deployment scaled to 6 replicas. Do not report the NGINX 6/6 result as observed until you run the NGINX steps and capture their output.

## 2. Objectives

1. To understand the architecture and basic components of a Kubernetes cluster.
2. To create and inspect a multi-node Kubernetes cluster using Kind.
3. To identify the roles of the Control Plane and Worker Nodes.
4. To inspect node health, resource capacity and Pod allocation.
5. To deploy an NGINX application using a Kubernetes Deployment.
6. To scale the application from 3 replicas to 6 replicas.
7. To demonstrate Kubernetes self-healing by deleting a running Pod and observing its replacement.
8. To verify the cluster, Deployment and application Pod status using `kubectl`.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Windows | Host operating system |
| Visual Studio Code | Editor and integrated terminal |
| PowerShell | Command execution environment |
| Docker Desktop | Container runtime |
| Kubernetes | Container orchestration |
| Kind | Local Kubernetes cluster creation |
| kubectl | Kubernetes command-line interface |
| NGINX | Sample web server application |

## 4. Environment Setup

The commands were executed using the **VS Code integrated PowerShell terminal** on Windows. Using the integrated terminal instead of opening PowerShell separately is equally valid.

### Tool verification

Run the following commands:

```powershell
docker version
kubectl version --client
kind version
```

The submitted cluster overview screenshot reports Kubernetes version `v1.36.1` and a three-node Kind cluster.

![Kind cluster overview](screenshots/01-kind-cluster-overview.png)

## 5. System Architecture

The experiment uses a local Kubernetes cluster created by Kind. Kind runs Kubernetes nodes as Docker containers.

- **Windows Host:** Provides the development environment.
- **VS Code + PowerShell:** Used to edit configuration and execute commands.
- **Docker Desktop:** Provides the container runtime.
- **Kind:** Creates and manages the local cluster.
- **Control Plane:** Manages cluster state and schedules workloads.
- **Worker Nodes:** Run application Pods.

### Architecture Diagram

<p align="center">
  <img src="images/kubernetes-architecture.png" alt="Kubernetes Kind cluster architecture showing Windows tools, control plane, two worker nodes and NGINX Pods" width="900">
</p>

### Cluster Node Verification

The submitted screenshots show the following node roles:

| Node | Role | Observed status |
|---|---|---|
| `desktop-control-plane` | Control Plane | Ready |
| `desktop-worker` | Worker Node | Ready |
| `desktop-worker2` | Worker Node | Ready |

**Control Plane**

![Control plane node status](screenshots/02-control-plane-node-status.png)

**Worker Node 1**

![Worker node status](screenshots/03-worker-node-status.png)

**Worker Node 2**

![Second worker node status](screenshots/04-worker2-node-status.png)

## 6. Experiment Workflow

1. Verify Docker, Kind and kubectl.
2. Configure the three-node cluster.
3. Create and inspect the cluster.
4. Inspect node health and resource allocation.
5. Deploy the NGINX application.
6. Scale the Deployment from 3 to 6 replicas.
7. Delete a Pod to test self-healing.
8. Verify the final Deployment and cluster state.

<p align="center">
  <img src="images/kubernetes-workflow.png" alt="Five-step workflow for creating a Kind cluster, deploying NGINX, scaling replicas, testing self-healing and verifying the final state" width="650">
</p>

## 7. Implementation

### Step 1: Configure the Kubernetes Cluster

Create `kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

This configuration defines one Control Plane and two Worker Nodes.

### Step 2: Create the Cluster

To create a cluster named `desktop`, run:

```powershell
kind create cluster --name desktop --config kind-config.yaml
```

If the cluster already exists, do not create it again. Check the existing cluster first:

```powershell
kind get clusters
kubectl config get-contexts
```

### Step 3: Verify Cluster Information

```powershell
kubectl cluster-info --context kind-desktop
kubectl get nodes -o wide
```

All three nodes should reach the `Ready` state.

### Step 4: Inspect Nodes and System Pods

```powershell
kubectl get nodes
kubectl get pods -n kube-system -o wide
kubectl describe node desktop-control-plane
kubectl describe node desktop-worker
kubectl describe node desktop-worker2
```

The screenshots in this repository also document node capacity and Pod allocation. The final submitted cluster verification is shown below.

![Final cluster verification](screenshots/17-final-cluster-verification.png)

The final screenshot shows three Ready nodes and the workload state visible in that run: `catalog-deployment` at 3/3 and `frontend-deployment` at 1/1.

### Step 5: Deploy NGINX with Three Replicas

Apply the included Deployment manifest:

```powershell
kubectl apply -f manifests/nginx-deployment.yaml
```

Or create it directly:

```powershell
kubectl create deployment web --image=nginx --replicas=3
```

Check the Deployment and Pods:

```powershell
kubectl get deployments
kubectl get pods -o wide
```

Wait until all three NGINX Pods are `Running` and ready.

### Step 6: Scale the Application from Three to Six Replicas

```powershell
kubectl scale deployment web --replicas=6
```

Verify the updated replica count:

```powershell
kubectl get deployments
kubectl get pods -o wide
```

The expected Deployment state after successful scaling is `6/6` ready replicas.

### Step 7: Demonstrate Kubernetes Self-Healing

First, identify an NGINX Pod:

```powershell
kubectl get pods -l app=nginx
```

Delete one of the listed Pods, replacing `<pod-name>` with its actual name:

```powershell
kubectl delete pod <pod-name>
```

Observe the Pods again:

```powershell
kubectl get pods -l app=nginx -o wide
```

The Deployment's ReplicaSet should create a replacement Pod to maintain the desired replica count. The replacement Pod has a new name; Kubernetes does not restore the deleted Pod itself.

### Step 8: Final Verification

```powershell
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
```

After completing the NGINX deployment and scaling steps, verify:

- Three cluster nodes are `Ready`.
- The `web` Deployment has 6 desired replicas.
- Six NGINX Pods are ready and running.
- A replacement Pod is created after a Pod is deleted.

Capture your own terminal screenshots for the NGINX deployment, scaling, self-healing and final 6/6 verification before marking these outcomes as completed.

## 8. Experimental Results and Observations

### Results directly visible in the submitted screenshots

| Observation | Submitted evidence |
|---|---|
| Kind cluster contains three nodes | Verified |
| Control Plane node is Ready | Verified |
| First Worker node is Ready | Verified |
| Second Worker node is Ready | Verified |
| Catalog Deployment | 3/3 ready in final screenshot |
| Frontend Deployment | 1/1 ready in final screenshot |
| NGINX scaled to six replicas | Not shown in submitted screenshots |
| NGINX self-healing replacement | Not shown in submitted screenshots |

### Expected NGINX experiment results after running Steps 5–8

| Experiment stage | Expected result |
|---|---|
| NGINX Deployment | 3 replicas ready |
| Application scaling | 6 replicas ready |
| Pod deletion | Selected Pod deleted |
| Self-healing | Replacement Pod created |
| Final verification | 6/6 replicas available |

## 9. Key Concepts Learned

### Kubernetes Cluster
A group of nodes managed by Kubernetes to run containerized applications.

### Control Plane
The component responsible for managing the cluster and maintaining its desired state.

### Worker Node
A node that runs application workloads in Pods.

### Pod
The smallest deployable unit in Kubernetes. It contains one or more containers.

### Deployment
A Kubernetes resource that manages application replicas and maintains the desired state.

### Scaling
Increasing or decreasing the number of application replicas.

### Self-Healing
Kubernetes controllers detect when the actual number of Pods differs from the desired count and create replacement Pods when required.

### Kind
Kind stands for Kubernetes IN Docker. It runs local Kubernetes clusters using Docker containers as nodes.

## 10. Conclusion

The submitted practical evidence demonstrates a three-node Kind Kubernetes cluster with one Control Plane and two Worker Nodes. The screenshots verify node readiness, resource information and the workload status visible during the experiment.

The included NGINX procedure demonstrates how to deploy an application, scale it from three to six replicas and test Kubernetes self-healing. The NGINX results should be recorded after executing those steps and capturing the corresponding terminal output.

---

## Experiment Information

- **Experiment:** Kubernetes Cluster Setup, Deployment, Scaling & Self-Healing Using Kind
- **Environment:** Windows – VS Code Integrated Terminal (PowerShell)
- **Cluster:** Kind – 1 Control Plane + 2 Worker Nodes
- **Application procedure:** NGINX
- **Submitted cluster evidence:** 3 Ready nodes

---

## Author

**Name:** Shreenidhi Dharwad  
**Programme:** 3rd year B.E. – Computer Science and Artificial Intelligence (CS-AI)  
**Institution:** KLE Technological University, Hubballi, Karnataka, India  
**Year:** 2026

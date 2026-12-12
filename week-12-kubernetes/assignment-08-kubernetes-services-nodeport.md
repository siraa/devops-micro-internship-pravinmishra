# Assignment 8 — Kubernetes Services (NodePort)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Create a healthy NGINX Deployment, expose it through a NodePort Service, test access using a node IP and NodePort, and observe how the Service behaves when a backend Pod is replaced.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the NodePort Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/nodeport`

![alt text](screenshots\sc1-T1-ass8-week12.png)

### Notes

**1. What is the difference between ClusterIP and NodePort?**

ClusterIP exposes a Service using an internal IP address that is accessible only from within the Kubernetes cluster by default. NodePort exposes the Service on a specific port on each Kubernetes node, allowing access from outside the cluster when the network configuration permits it.

**2. What does a NodePort Service allow users to do?**

A NodePort Service allows users to access an application running inside Kubernetes through the IP address of a node and a specific port. It makes the application accessible from outside the cluster without requiring a LoadBalancer Service.

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create a healthy NGINX Deployment that can act as the backend for the NodePort Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![alt text](screenshots\sc17-T6-ass7-week12.png)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![alt text](screenshots\sc3-T2-ass8-week12.png)

### Notes

**1. Which label will the NodePort Service use to find the NGINX Pods?**

app: nginx

**2. Why must the Pods be ready before they can receive Service traffic?**

Because Kubernetes only routes Service traffic to ready Pods. The readiness probe confirms that the application is able to handle requests.

**3. What port does the NGINX container listen on?**

Port 80

---

# Task 3 — Create the NodePort Service

## Goal

Create a NodePort Service that exposes the NGINX application through a port on every cluster node.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-nodeport.yaml` manifest

![alt text](screenshots\sc4-T3-ass8-week12.png)

---

#### Screenshot 5 — Output showing the NodePort Service and its endpoints or EndpointSlices

![alt text](screenshots\sc5-T3-ass8-week12.png)
![alt text](screenshots\sc5.1-T3-ass8-week12.png)
![alt text](screenshots\sc5.2-T3-ass8-week12.png)

### Notes

**1. What is the purpose of `type: NodePort`?**

The purpose of type: NodePort is to expose a Kubernetes Service on a specific port on every cluster node. This allows users to access the application from outside the cluster using a node's IP address and the assigned NodePort, provided network connectivity is available.

**2. What is the difference between `port`, `targetPort`, and `nodePort`?**

port: The port exposed by the Kubernetes Service.

targetPort: The port on the application container where traffic is forwarded.

nodePort: The port opened on each Kubernetes node to allow external access to the Service.

In this lab, the Service port is 80, the targetPort is 80, and Kubernetes automatically assigned NodePort 30212.

**3. What NodePort was assigned or selected in your environment?**

Kubernetes automatically assigned NodePort 30212 to the nginx-svc-nodeport Service.

**4. Why do Service endpoints need ready Pods?**

Service endpoints need ready Pods to ensure that traffic is sent only to healthy Pods capable of handling requests. Kubernetes uses readiness probes to determine whether a Pod is ready to receive traffic. If a Pod is not ready, it is excluded from the Service endpoints.

---

# Task 4 — Find a Node IP and Test the NodePort

## Goal

Find a reachable node IP and access the NodePort Service.

### Evidence

#### Screenshot 6 — Output of `kubectl get nodes -o wide`

![alt text](screenshots\sc6-T4-ass8-week12.png)

---

#### Screenshot 7 — Output showing the `tester` Pod running

![alt text](screenshots\sc7-T4-ass8-week12.png)

---

#### Screenshot 8 — Successful NodePort response from the laptop or the `tester` Pod

If neither route is supported by your environment, include the failed request output and ready endpoint evidence, and explain the limitation in your Notes.

![alt text](screenshots\sc8.1-T4-ass8-week12 - Copie.png)

### Notes

**1. Which node IP and NodePort did you test?**

I tested the NodePort Service using the Kubernetes node IP 172.19.0.2 and NodePort 30212.

**2. Was your laptop able to reach the NodePort directly? Explain your result.**

No. My Ubuntu/WSL environment could not reach the NodePort directly. The connection timed out after 5 seconds. This happened because the Kind node runs inside a Docker container on a private network, and its internal IP was not directly accessible from my laptop environment.

However, I successfully tested the NodePort from inside the Kubernetes cluster using a BusyBox tester Pod, which returned the NGINX welcome page.

**3. Why can external NodePort access behave differently in Minikube, kind, Docker Desktop, and cloud clusters?**

External NodePort access depends on the networking configuration of each Kubernetes environment:

Minikube: Access depends on the driver and network configuration; sometimes a tunnel or specific access method is required.

Kind: Kubernetes nodes run as Docker containers, so their internal IPs and NodePorts may not be directly accessible from the host without port mapping.

Docker Desktop: Kubernetes runs inside Docker Desktop's managed environment, which handles networking and port forwarding differently.

Cloud clusters: Access depends on the cloud network configuration, firewall rules, security groups, routing, and whether the node has a reachable IP address.

Therefore, NodePort does not guarantee that a Service is automatically reachable from every external machine.

---

# Task 5 — Optional: Test the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and restore the correct selector.

Complete the Evidence and Notes below only if you attempted this optional task.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![alt text](screenshots\sc9-T5-ass8-week12 - Copie.png)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![alt text](screenshots\sc10-T5-ass8-week12.png)

---

#### Screenshot 11 — Restored endpoints or EndpointSlices after applying the original Service manifest

![alt text](screenshots\sc11-T5-ass8-week12.png)

### Notes

**1. Why did the Service endpoints become empty?**

The Service endpoints became empty because the Service selector was changed to app=does-not-match, which did not match the labels of the NGINX Pods (app=nginx). As a result, Kubernetes could not find any matching Pods.

**2. Why is NodePort only useful when matching ready Pods exist?**

NodePort exposes the Service through a port on the Kubernetes node, but it still needs matching Ready Pods to receive and handle incoming traffic. Without available endpoints, the Service has no backend to forward requests to.

**3. How did you restore the backend connectivity?**

I restored backend connectivity by changing the Service selector back to app=nginx and applying the original Service configuration. Kubernetes updated the Service endpoints with the two Ready NGINX Pods. I then tested the NodePort again from the tester Pod and successfully received the NGINX welcome page.

---

# Task 6 — Observe Resilience During Pod Churn

## Goal

Delete one NGINX Pod and observe its replacement while the Service continues routing traffic to available Pods.

### Evidence

#### Screenshot 12 — Output of the Pod deletion command

![alt text](screenshots\sc12-T6-ass8-week12.png)

---

#### Screenshot 13 — Output showing the replacement Pod and two running, ready Pods

![alt text](screenshots\sc12-T6-ass8-week12.png)

### Notes

**1. What happened after you deleted one Pod?**

After deleting one NGINX Pod, Kubernetes automatically created a replacement Pod. The new Pod became Running and Ready, while the other NGINX Pod continued running.

**2. Which Kubernetes resource created the replacement Pod?**

The ReplicaSet created the replacement Pod to maintain the desired number of two replicas specified by the Deployment.

**3. Why can the NodePort Service continue working during Pod churn?**

when Pods are deleted or replaced. It forwards traffic to the available and Ready Pods, allowing the application to remain accessible during Pod churn.

---

# Task 7 — Share Your NodePort Learning on LinkedIn

## Goal

Share what you learned about NodePort Services, backend Pods, and network access in your Kubernetes environment.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your NodePort Service lab

![alt text](screenshots\sc14-T7-link-ass8-week12.png)

#### Linkedin post link

https://lnkd.in/p/dUZnB_ww

---

# Submission Instructions

- Include the completed YAML manifests created during the lab.
- Add all required screenshots: Screenshots 1–8 and 12–14.
- Include Screenshots 9–11 only if you attempted optional Task 5.
- Complete the Notes for Tasks 1–4 and Task 6.
- Complete Task 5 Notes only if you attempted that task.
- Use clear, readable screenshots showing the relevant commands and outputs.
- Ensure your full name is visible in the required screenshots.
- If NodePort access is restricted by your environment, include the failed request output, ready endpoint evidence, and an explanation.
- Do not expose passwords, access tokens, private keys, kubeconfig contents, or account IDs.

---

# Completion Checklist

- [ ] Created and entered `~/k8s-labs/services/nodeport` (Screenshot 1)
- [ ] Created and applied the NGINX Deployment manifest (Screenshot 2)
- [ ] Confirmed successful rollout and two ready NGINX Pods (Screenshot 3)
- [ ] Created the NodePort Service manifest (Screenshot 4)
- [ ] Verified the Service and its endpoints or EndpointSlices (Screenshot 5)
- [ ] Recorded the assigned or selected NodePort
- [ ] Identified a node IP (Screenshot 6)
- [ ] Confirmed that the `tester` Pod is running (Screenshot 7)
- [ ] Tested NodePort access, or documented the environment limitation with evidence (Screenshot 8)
- [ ] Optional: Tested and restored the Service selector (Screenshots 9–11)
- [ ] Deleted one NGINX Pod (Screenshot 12)
- [ ] Confirmed the replacement Pod and two running, ready Pods (Screenshot 13)
- [ ] Completed all required Notes
- [ ] Published the LinkedIn post (Screenshot 14)
- [ ] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*

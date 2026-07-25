# Kubernetes Project 2 - Deploy an Application Using Pods

## 📌 Objective

Deploy and manage an Nginx application using Kubernetes Pods on a local Minikube cluster.

---

## 📖 Project Overview

This project demonstrates the fundamentals of Kubernetes by deploying an Nginx container using a Pod YAML definition.

The project covers:

- Creating a Kubernetes Pod
- Deploying the Pod
- Verifying Pod status
- Viewing Pod logs
- Accessing the container
- Port forwarding
- Browser testing
- Cleaning up Kubernetes resources

---

## 🏗️ Architecture Diagram

![Kubernetes Architecture](architecture/kubernetes-pod-architecture.png)

This diagram shows the complete request flow from the developer machine to the running Nginx application inside the Minikube Kubernetes cluster.

---

## 🛠️ Technologies Used

- Kubernetes
- Minikube
- Docker Desktop
- kubectl
- YAML
- Nginx

---

## 📂 Project Structure

```text
Project6-Deploy-Application-Using-Kubernetes-Pods
│
├── kubernetes
│   └── pod.yaml
├── screenshots
├── architecture
├── docs
└── README.md
```

---

## 🚀 Steps Performed

1. Started Minikube
2. Verified Kubernetes cluster
3. Created Pod YAML
4. Applied YAML
5. Verified Pod status
6. Viewed Pod logs
7. Accessed Pod using kubectl exec
8. Port Forwarded the application
9. Verified Nginx in browser
10. Deleted the Pod

---

## 📸 Screenshots

Include screenshots from each important step in the `screenshots` folder.

---

## 📚 Commands Used

```bash
minikube start

kubectl get nodes

kubectl apply -f kubernetes/pod.yaml

kubectl get pods

kubectl describe pod nginx-pod

kubectl logs nginx-pod

kubectl exec -it nginx-pod -- /bin/sh

kubectl port-forward pod/nginx-pod 8080:80

kubectl delete pod nginx-pod
```

---

## ✅ Expected Output

- Kubernetes Pod Running
- Nginx Accessible on localhost:8080
- Pod Successfully Deleted

---

## 📖 Learning Outcomes

- Understanding Kubernetes Pods
- Writing YAML manifests
- Managing Pods using kubectl
- Viewing logs
- Container troubleshooting
- Port forwarding
- Kubernetes resource cleanup

---

## 👩‍💻 Author

**Pranjali Malode**

GitHub: https://github.com/pranjalimalode95

# 🚀 Kubernetes Deployment + Scaling + Rollout (Task 16)

## 📌 Objective
Deploy an Nginx application using Kubernetes and perform:
- Scaling
- Rolling updates
- Rollback
- Health Probes configuration

---

## 🛠 Tools Used
- Minikube
- kubectl
- Kubernetes

---

## 📂 Project Structure

task-16-kubernetes/
│
├── deployment.yml
├── screenshots/
└── README.md

---

## 🚀 Deployment

```bash
kubectl apply -f deployment.yml
📈 Scaling
bash
Copy code
kubectl scale deployment nginx-deployment --replicas=5
🔄 Rolling Update
bash
Copy code
kubectl set image deployment/nginx-deployment nginx=nginx:1.26
⏪ Rollback
bash
Copy code
kubectl rollout undo deployment/nginx-deployment
❤️ Health Checks
Liveness Probe

Readiness Probe

🎯 Outcome
Successfully deployed scalable Kubernetes workloads and managed production-style rollouts.

yaml
Copy code

---

# 📸 Screenshots You Must Take

Run and screenshot:

1. `kubectl get deploy`
2. `kubectl get rs`
3. `kubectl get pods`
4. `kubectl rollout history`
5. `kubectl rollout status`
6. Rollback output

---

# ✅ Final Outcome

After completing this:

✔ You understand Deployment  
✔ You understand ReplicaSet  
✔ You can scale workloads  
✔ You can perform rolling updates  
✔ You can rollback safely  
✔ You understand production health checks  

---









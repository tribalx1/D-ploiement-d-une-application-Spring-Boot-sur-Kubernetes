# 🚀 D-ploiement d'une application Spring Boot sur Kubernetes (TP33)

[![Spring Boot](https://img.shields.io/badge/Spring-Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

Bienvenue dans le guide de déploiement de l'application Spring Boot sur un cluster Kubernetes. Ce projet démontre l'intégration continue et le déploiement de microservices modernes.

---

## 📂 Structure du Projet

L'architecture du dépôt est organisée de la manière suivante :

| Fichier / Dossier | Description |
| :--- | :--- |
| 🐳 `Dockerfile` | Configuration de l'image Docker optimisée pour l'application. |
| ⚙️ `k8s-configmap.yaml` | Gestion des variables d'environnement et configurations externes. |
| 🏗️ `k8s-deployment.yaml` | Définition des pods, réplicas et stratégie de déploiement. |
| 🌐 `k8s-service.yaml` | Exposition de l'application via un Service (LoadBalancer/NodePort). |
| 📂 `src/` | Code source Java (Spring Boot REST API). |
| 📦 `pom.xml` | Fichier de configuration Maven pour la gestion des dépendances. |

---

## 🛠️ Guide d'Exécution Rapid

Suivez ces étapes pour mettre en ligne l'application :

### 1. Compilation du Projet
Générez l'archive JAR exécutable :
```bash
./mvnw clean package
```

### 2. Construction de l'Image Docker
Containerisez l'application Spring Boot :
```bash
docker build -t demo-k8s:latest .
```

### 3. Déploiement Kubernetes
Appliquez les manifestes YAML sur votre cluster (Minikube, K8s, etc.) :

```bash
kubectl apply -f k8s-configmap.yaml
kubectl apply -f k8s-deployment.yaml
kubectl apply -f k8s-service.yaml
```

### 4. Accès à l'Application
Une fois déployée, l'application est accessible sur le port **30033** de votre nœud Kubernetes.

---

## 👤 Auteur
**Projet TP33** - Janvier 2026
*Déploiement Cloud Native & Orchestration*

---
<p align="center">
  Fait avec ❤️ pour l'excellence technique.
</p>

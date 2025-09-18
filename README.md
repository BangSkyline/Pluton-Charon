# 🛠️ Prérequis : 

Docker installé ✔️
Docker Compose ✔️
Un réseau Docker nommé cosmos (créé manuellement ou via le compose)

```bash
(docker network create cosmos --subnet=192.168.95.0/24 --gateway=192.168.95.1)
```

## 🚀 Déploiement :

✅ Les services s’exécutent : 

Prometheus → http://localhost:8180
Grafana → http://localhost:8184
cAdvisor → http://localhost:8183

## 🖼️ Accès aux dashboards :

🌐 Grafana :

URL : http://localhost:8184
Login : admin
Mot de passe : Skyline
à changer dans le compose


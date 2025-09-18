# 📂 Structure du projet :

├── dashboards
│   ├── Grafana_Dashboard.json
│   ├── Grafana_Dashboard_prom_2.json
│   ├── Grafana Dashboard With Service.json
│   ├── HighLoadDashboard.json
│   └── System_Monitoring.json
├── docker-compose.yml
├── grafana
│   ├── config.monitoring
│   └── provisioning
│       ├── dashboards
│       │   ├── dashboard.yml
│       │   └── Docker Prometheus Monitoring-1571332751387.json
│       └── datasources
│           └── datasource.yml
├── images
│   ├── Add_Data_Source.png
│   ├── Dashboard.png
│   ├── Import_Dashboard.png
│   └── mac-filesystem.png
├── prometheus
│   ├── alert.rules
│   ├── Dockerfile
│   └── prometheus.yml
└── README.md

## 🛠️ Prérequis : 

Docker installé ✔️
Docker Compose ✔️
Un réseau Docker nommé cosmos (créé manuellement ou via le compose)

```bash
(docker network create cosmos --subnet=192.168.95.0/24 --gateway=192.168.95.1)
```

### 🚀 Déploiement :

✅ Les services s’exécutent : 

Prometheus → http://localhost:8180
Grafana → http://localhost:8184
cAdvisor → http://localhost:8183

### 🖼️ Accès aux dashboards :

🌐 Grafana :

URL : http://localhost:8184
Login : admin
Mot de passe : Skyline
à changer dans le compose


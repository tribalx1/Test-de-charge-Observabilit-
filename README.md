# 🚀 TP27 - Test de charge & Observabilité des Microservices

![Banner](banner.png)

## 📋 Présentation du Projet
Ce projet est une démonstration pratique de l'architecture microservices orientée performance et observabilité. Il met en œuvre deux services Spring Boot orchestrés via Docker, avec des scripts automatisés pour valider la robustesse du système sous charge.

## 🏗️ Architecture du Système
Le projet se compose de deux briques fondamentales :
- **`book-service`** 📖 : Service central gérant le catalogue et l'inventaire des livres.
- **`pricing-service`** 💰 : Service dédié au calcul dynamique des tarifs.

## 🛠️ Stack Technique
- **Framework** : Spring Boot 3.x
- **Langage** : Java 17+
- **Conteneurisation** : Docker & Docker Compose
- **Build Tool** : Maven
- **Scripting** : PowerShell & Bash

## 🚀 Démarrage Rapide

### Prérequis
- Docker Desktop installé et fonctionnel.
- Java 17+ (pour le développement local).

### Lancement avec Docker
Pour démarrer l'ensemble de l'infrastructure en une seule commande :

```bash
# Se placer dans le dossier du projet
cd tp27

# Compiler et lancer les services
docker-compose up --build
```

## 📈 Tests de Charge
Des outils de test de charge sont inclus pour évaluer la réactivité du `book-service`.

### Sur Windows (PowerShell) :
```powershell
./loadtest.ps1
```

### Sur Linux/Mac (Bash) :
```bash
chmod +x loadtest.sh
./loadtest.sh
```

## 📂 Structure du Répertoire
```text
tp27/
├── book-service/        # Logique métier des livres
├── pricing-service/     # Gestion des prix
├── docker-compose.yml   # Orchestration des conteneurs
├── banner.png           # Visuel du projet
├── loadtest.ps1         # Script de charge Windows
└── loadtest.sh          # Script de charge Unix
```

---
⭐ *Projet réalisé dans le cadre du TP27 - Janvier 2026.*

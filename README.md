# Projet d'audit de sécurité - CarManager

Application Spring Boot (backend) + React (frontend) pour le projet d'audit offensif et de sécurisation.

## Prérequis
- Java 8 (`sudo apt install openjdk-8-jdk`)
- MariaDB
- Node.js + npm

## Installation base de données
```bash
sudo mariadb -e "CREATE DATABASE IF NOT EXISTS cardb; CREATE USER IF NOT EXISTS 'carapp'@'localhost' IDENTIFIED BY 'TestPass123'; GRANT ALL PRIVILEGES ON cardb.* TO 'carapp'@'localhost'; FLUSH PRIVILEGES;"
```

## Lancer le backend (port 8081)
```bash
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn spring-boot:run
```

## Lancer le frontend (port 5173)
```bash
cd frontend
npm install
npm run dev
```

## Comptes de test
| Username | Password | Rôle |
|---|---|---|
| user | U$er2026!Secure | USER |
| admin | Adm1n2026!Secure | ADMIN |

## Vulnérabilités déjà identifiées
Voir rapport d'audit — clé JWT faible, pas de claim de rôle, identifiants faibles, pas de rate-limiting, CORS mal configuré, coût bcrypt faible.

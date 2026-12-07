# TP 24 — Conteneurisation Spring Angular (Smart Home)

Application full-stack **Smart Home** conteneurisée : backend **Spring Boot + MySQL**, frontend
**Angular servi par Nginx**, base administrée via **phpMyAdmin**, le tout orchestré par **docker-compose**.

## Frontend Angular (données réelles chargées via l'API)

![Frontend](screenshots/01-angular-frontend.png)

## Docker Compose : 4 conteneurs en exécution

![Docker Compose](screenshots/02-docker-compose.png)

## Persistance MySQL (phpMyAdmin)

![phpMyAdmin](screenshots/03-phpmyadmin.png)

## Structure du projet

```text
tp24-conteneurisation-spring-angular
├── Smart_Home_back/        # Spring Boot 3.1 (JPA, MySQL) + Dockerfile multi-stage Maven
├── smartHome-front/        # Angular 14 + Dockerfile multi-stage Node -> Nginx + nginx.conf
├── docker-compose.yml      # mysql, backend, frontend, phpmyadmin
├── .env                    # variables MySQL
└── screenshots/
```

## Exécution

```bash
docker compose up -d --build
# Frontend    : http://localhost:4200
# Backend API : http://localhost:18085/api/controller/appareil/
# phpMyAdmin  : http://localhost:8081
```

# Smart Home · Angular et Spring Boot

Ce tableau de bord permet de classer des appareils par catégorie et de changer leur état, un par un ou tous à la fois. L’interface Angular enregistre les changements dans MySQL via une API Java. Les appareils sont simulés.

[Interface Angular](smartHome-front/src/app/modules/list-appareil/list-appareil.component.ts) · [API Spring Boot](Smart_Home_back/src/main/java/com/example/appareil/cotroller/AppareilController.java) · [Docker Compose](docker-compose.yml)

![Huit appareils de démonstration répartis entre éclairage, climat, sécurité et audio, avec un interrupteur par appareil](screenshots/smart-home.jpg)

*Vue des appareils avec des données de démonstration. La base est vide au premier démarrage.*

## Essayer en local

Avec Docker et le plugin Compose, lancer les quatre services depuis la racine du dépôt.

```bash
docker compose up -d --build
docker compose ps
```

1. Dans [Categories](http://localhost:4200/category), cliquer sur **Add Category** et créer la catégorie **Lumière**.
2. Dans [Devices](http://localhost:4200/devices), cliquer sur **new**, saisir **Lampe** et **Salon**, choisir une image et la catégorie, puis cliquer sur **Save**.
3. Actionner l’interrupteur de la lampe et recharger la page pour vérifier que son état persiste. Avec plusieurs appareils, essayer **Switch All On** ou **Switch All Off**.

La [liste JSON](http://localhost:18085/api/controller/appareil/) permet de vérifier la valeur de `state` pour chaque appareil. [phpMyAdmin](http://localhost:8081) donne accès aux tables MySQL. Pour arrêter les services en conservant les données, utiliser `docker compose down`.

## Du clic à la base de données

| Étape | Traitement |
| --- | --- |
| [Angular 14 et PrimeNG](smartHome-front/src/app/modules/list-appareil/list-appareil.component.html) | Chaque interrupteur reflète la propriété `state` de l’appareil. |
| [Service HTTP TypeScript](smartHome-front/src/app/controller/service/appareils.service.ts) | Pour un seul appareil, Angular envoie son identifiant et son nouvel état avec `PUT /api/controller/appareil/id/{id}`. |
| [Nginx](smartHome-front/nginx.conf) | Nginx sert l’application compilée et relaie les requêtes `/api/` vers Spring Boot sur le réseau Docker. |
| [Service Java 17](Smart_Home_back/src/main/java/com/example/appareil/service/AppareilService.java) | Le service charge l’appareil, modifie son état et l’enregistre avec Spring Data JPA dans MySQL 8. |

Les builds en plusieurs étapes séparent la compilation de l’exécution pour [Angular](smartHome-front/Dockerfile) et [Spring Boot](Smart_Home_back/Dockerfile).

[Conteneurs en exécution](screenshots/02-docker-compose.png) · [Données dans MySQL](screenshots/03-phpmyadmin.png)

Projet pédagogique · TP 24 de conteneurisation

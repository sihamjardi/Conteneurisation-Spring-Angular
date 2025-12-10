# Conteneurisation Spring Angular

 ## Organiser la structure du projet


```
git colone https://github.com/lachgar/smarthouse.git.
```

<img width="192" height="160" alt="image" src="https://github.com/user-attachments/assets/85d87dbf-ec50-4d1b-850b-a49a1e4fff74" />

---

## Créer les Dockerfiles

<img width="305" height="360" alt="image" src="https://github.com/user-attachments/assets/e9292af1-dcb1-4a60-af96-8634eb02fa55" />

---

## Construire les images Docker

```docker-compose.yml
version: '3'
services:
  mysql:
    image: mysql:latest
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: smart-house
    ports:
      - "3306:3306"

  backend:
    build:
      context: ./Smart_Home_back
    ports:
      - "8085:8085"
    depends_on:
      mysql:
        condition: service_started
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart-house
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root
    healthcheck:
      test: "/usr/bin/mysql --user=root --password=root --execute \"SHOW DATABASES;\""
      interval: 5s
      timeout: 2s
      retries: 100

  frontend:
    build:
      context: ./smartHome-front
    ports:
      - "80:80"
    depends_on:
      backend:
        condition: service_started

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "8081:80"
```

---

## Lancer les conteneurs

<img width="853" height="456" alt="Capture d&#39;écran 2025-12-10 110644" src="https://github.com/user-attachments/assets/cfec55ad-b28c-4744-a793-6a9fca37aaf1" />

---

## Vérifier l'état des conteneurs

<img width="853" height="453" alt="Capture d&#39;écran 2025-12-10 110635" src="https://github.com/user-attachments/assets/c2bc80d8-2778-4f34-a864-4c6b98f3c87a" />

---

## Accéder à l'application

### http://localhost

<img width="931" height="494" alt="Capture d&#39;écran 2025-12-10 111905" src="https://github.com/user-attachments/assets/72165e2d-17ec-464e-8783-7b320925a787" />

### http://localhost:8081
<img width="931" height="461" alt="Capture d&#39;écran 2025-12-10 112925" src="https://github.com/user-attachments/assets/c7cc2f85-d70c-4338-b2b7-b8a4167c7c82" />

---

## Docker

<img width="960" height="469" alt="image" src="https://github.com/user-attachments/assets/444e1dc3-1654-4a47-9cf0-7cd0533318c9" />


---

## Auteur

**Nom :** JARDI Siham

**Cours :** Architecture Microservices : Conception, Déploiement et Orchestration

**Date :** Decembre 2025

**Encadré par :** Pr.Mohamed LACHGHAR











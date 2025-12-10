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


















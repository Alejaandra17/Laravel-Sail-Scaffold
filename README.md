# Laravel Development Environment with Containers

Author: Alejandra Fernández López

This project follows is a guide to create a Laravel environment using Docker and Laravel Sail.

## 1. Prerequisites
* Docker Desktop
* WSL 2 (Windows)
* Terminal

---

## 2. Project Scaffolding

Instead of installing PHP or Composer locally, we will use a temporary Docker container to generate the project structure.

 2.1 Open your terminal and navigate to the directory where you want to host the project.

 2.2 Run the following command (replace project-name with your desired name):

```
curl -s "https://laravel.build/project-name" | bash
```

 ![](assets/img/img1.png)
---

## 3. Laravel Sail Configuration

Laravel Sail is a light-weight command-line interface for interacting with Laravel's default Docker environment.

 3.1 Navigate to the newly created directory:

```
cd project-name
```

 3.2 Start the container environment for the first time:

```
./vendor/bin/sail up -d
```
 ![](assets/img/img2.png)
---

## 4. Service and Container Management

Laravel Sail automatically configures a complete stack that includes:

· PHP 8.x

· Nginx (Web Server)

· MySQL (Database)

· Redis (Cache)

To verify that the containers are running correctly, you can list the active services:

```
docker ps
```

---

## 5. Running Migrations and Testing

Once the containers are active, we must prepare the database and verify access to the framework.

 5.1 **Migrate the database:** Run the following command to create the initial tables inside the MySQL container:

```
./vendor/bin/sail artisan migrate
```
 5.2 **Access test:** Open your web browser and go to the following address: http://localhost

 ![](assets/img/img3.png)

---

 ## 6. Useful Maintenance Commands

 To manage the environment efficiently, use the following commands:

 · Stop the containers./vendor/bin/sail stop

 · Start the containers./vendor/bin/sail up -d

 · Run Composer commands./vendor/bin/sail composer install
 
 · Run unit tests./vendor/bin/sail test

 ---
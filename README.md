# Docker + PHP 8.1 + Xdebug 3 + MySQL 8 + Nginx 1.21 + Symfony Boilerplate 🐳

## Description

This is a basic stack for **create and running Symfony project** into Docker containers.
Here are the docker-compose built images:

- `nginx`, acting as the webserver v1.21.
- `php`, the PHP-FPM container with the 8.1 version of PHP. Xdebug is available by default.
- `mysql` which is the MySQL database container with a **MySQL 8.0** image.

## Directory strcuture

```
Project (/var/www/)
├── docker
│   ├── mysql
│   ├── nginx
│   └── php
└── app
    └── .. all symfony content
```

## Installation

### 🚀 Option 1: Quick Start (Recommended)

1. Clone this repository.
2. (Optional) Customize your local domain by editing the variable `NGINX_SERVER_NAME` in [`docker/.env`](docker/.env#L11) **before** running the setup.
3. From the project root, run:
   ```
   chmod +x setup.sh
   ./setup.sh
   ```
   This script will:
   - Build and start all containers.
   - If `/app` is empty, it will create a new Symfony project automatically.
   - Set correct permissions for the `var` directory.


## Xdebug

Available by default. Configure `/docker/php/xdebug.ini`

- In case you want to deactivate it:

```
xdebug.mode=off
```

- In case you need debug only requests with IDE KEY: PHPSTORM from frontend in your browser:

```
xdebug.start_with_request = no
xdebug.idekey=PHPSTORM
```

- In case you need debug any request to an api (by default):

```
xdebug.start_with_request = yes
```

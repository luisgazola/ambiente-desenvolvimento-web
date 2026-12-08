<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=docker,nginx,php,mysql,postgres,mongodb,wordpress" alt="Docker, Nginx, PHP, MySQL, PostgreSQL, MongoDB and WordPress" />
</p>

<h1 align="center">Ambiente de Desenvolvimento Web</h1>

<p align="center">
  PHP development environment with Docker Compose on the LEMPP stack (Linux, Nginx, MySQL, PHP and PostgreSQL), with MongoDB, phpMyAdmin and WordPress ready to use. A single <code>docker compose up</code> starts the web server, PHP-FPM 8.0 with the main extensions and WP-CLI, three databases with init scripts and the admin interfaces — handy for studying and prototyping PHP applications without installing anything on your machine.
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-16a34a?style=flat-square"></a>
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="PHP 8.0" src="https://img.shields.io/badge/PHP-8.0-777BB4?style=flat-square&logo=php&logoColor=white">
  <img alt="Nginx 1.24" src="https://img.shields.io/badge/Nginx-1.24-009639?style=flat-square&logo=nginx&logoColor=white">
  <img alt="WordPress 6.4" src="https://img.shields.io/badge/WordPress-6.4-21759B?style=flat-square&logo=wordpress&logoColor=white">
</p>

<p align="center">
  <a href="#-getting-started">Getting started</a> ·
  <a href="#️-running-the-tests">Tests</a> ·
  <a href="#-deployment">Deployment</a> ·
  <a href="#️-built-with">Built with</a> ·
  <a href="#️-contributing">Contributing</a> ·
  <a href="#-license">License</a>
</p>

> [!WARNING]
> This environment is meant **for development only**: it shows every PHP error, exposes the database ports and uses sample passwords.

## 🚀 Getting started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

See **[Deployment](#-deployment)** for the precautions to take before using any of this outside your machine.

### 📋 Prerequisites

[Docker](https://docs.docker.com/get-docker/) with the [Docker Compose](https://docs.docker.com/compose/install/) plugin, and the ports below free:

| Service | Port |
| :--- | :--- |
| Nginx (application) | `8080` |
| WordPress | `8081` |
| phpMyAdmin | `8888` |
| PHP-FPM | `9000` |
| MySQL | `3306` |
| PostgreSQL | `5432` |
| MongoDB | `27017` |

```bash
docker --version && docker compose version
```

### 🔧 Installing

Clone the repository:

```bash
git clone https://github.com/luisgazola/ambiente-desenvolvimento-web.git
cd ambiente-desenvolvimento-web
```

Create the environment file from the example and adjust the passwords:

```bash
cp env-example .env
```

Create the source and data folders:

```bash
mkdir -p src/{config,controllers,models,public,routes,tests,views,wordpress}
mkdir -p docker/{mysql/mysql-data,postgres/postgres-data,mongodb/mongodb-data}
```

Start the services:

```bash
docker compose up -d
```

For a quick demo, create a PHP page and open `http://localhost:8080`:

```bash
echo '<?php phpinfo();' > src/public/index.php
```

WordPress is at `http://localhost:8081` and phpMyAdmin at `http://localhost:8888`.

<details>
<summary><strong>Customization</strong></summary>

* **Nginx:** [`docker/nginx/nginx.conf`](docker/nginx/nginx.conf) (root at `src/public`).
* **PHP:** [`docker/php/Dockerfile`](docker/php/Dockerfile) — PDO, mysqli, pdo_pgsql, mbstring, opcache, bcmath and mongodb extensions, plus WP-CLI.
* **MySQL:** [`docker/mysql/mysql-init/init.sql`](docker/mysql/mysql-init/init.sql), run on first start.
* **PostgreSQL:** [`docker/postgres/postgres-init/init.sql`](docker/postgres/postgres-init/init.sql), run on first start.

</details>

## ⚙️ Running the tests

The environment has no automated tests of its own; the `src/tests` folder is reserved for your application's tests.

### 🔩 Break down into end to end tests

Check that every container is up and that each database responds, to be sure the whole stack started correctly:

```bash
docker compose ps
docker compose exec mysql mysqladmin ping -u root -p
docker compose exec postgres pg_isready
docker compose exec php php -m
```

### ⌨️ And coding style tests

Validate the `docker-compose.yml` syntax and the Nginx configuration before pushing changes:

```bash
docker compose config --quiet
docker compose exec nginx nginx -t
```

## 📦 Deployment

This repository is not meant for production. To publish an application built here, turn off PHP error display, change every password in `.env`, do not expose the database ports or phpMyAdmin, and use images with supported versions.

To stop the environment: `docker compose down` (data stays in `docker/*/*-data`).

## 🛠️ Built with

* [Docker Compose](https://docs.docker.com/compose/) - Service orchestration
* [Nginx 1.24](https://nginx.org/) - Web server
* [PHP 8.0-FPM](https://www.php.net/) + [WP-CLI](https://wp-cli.org/) - PHP runtime
* [MySQL 8.0](https://www.mysql.com/), [PostgreSQL 16](https://www.postgresql.org/) and [MongoDB 4.4](https://www.mongodb.com/) - Databases
* [phpMyAdmin 5.2](https://www.phpmyadmin.net/) - MySQL administration
* [WordPress 6.4](https://wordpress.org/) - CMS

## 🖇️ Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests. For big changes, open an issue first.

## 📌 Versioning

We use [SemVer](https://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/luisgazola/ambiente-desenvolvimento-web/tags).

## ✒️ Authors

* **Luís Fernando Gazola** - *Initial work* - [luisgazola](https://github.com/luisgazola)

See also the list of [contributors](https://github.com/luisgazola/ambiente-desenvolvimento-web/graphs/contributors) who participated in this project.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎁 Acknowledgements

* Leave a ⭐ on the repository;
* Tell other people about this project 📢;
* Buy a teammate a coffee ☕;
* Say thanks publicly 🫂.

---

<p align="center">
  ⌨️ with ❤️ by <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>

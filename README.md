<p align="right">
  <strong>Português</strong> · <a href="README.en-US.md">English</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=docker,nginx,php,mysql,postgres,mongodb,wordpress" alt="Docker, Nginx, PHP, MySQL, PostgreSQL, MongoDB e WordPress" />
</p>

<h1 align="center">Ambiente de Desenvolvimento Web</h1>

<p align="center">
  Ambiente de desenvolvimento PHP com Docker Compose na pilha LEMPP (Linux, Nginx, MySQL, PHP e PostgreSQL), com MongoDB, phpMyAdmin e WordPress prontos para uso. Um único <code>docker compose up</code> sobe servidor web, PHP-FPM 8.0 com as principais extensões e WP-CLI, três bancos de dados com scripts de inicialização e as interfaces de administração — ideal para estudar e prototipar aplicações PHP sem instalar nada na máquina.
</p>

<p align="center">
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16a34a?style=flat-square"></a>
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="PHP 8.0" src="https://img.shields.io/badge/PHP-8.0-777BB4?style=flat-square&logo=php&logoColor=white">
  <img alt="Nginx 1.24" src="https://img.shields.io/badge/Nginx-1.24-009639?style=flat-square&logo=nginx&logoColor=white">
  <img alt="WordPress 6.4" src="https://img.shields.io/badge/WordPress-6.4-21759B?style=flat-square&logo=wordpress&logoColor=white">
</p>

<p align="center">
  <a href="#-começando">Começando</a> ·
  <a href="#️-executando-os-testes">Testes</a> ·
  <a href="#-implantação">Implantação</a> ·
  <a href="#️-construído-com">Construído com</a> ·
  <a href="#️-colaborando">Colaborando</a> ·
  <a href="#-licença">Licença</a>
</p>

> [!WARNING]
> Este ambiente é destinado **apenas para desenvolvimento**: exibe todos os erros do PHP, expõe as portas dos bancos e usa senhas de exemplo.

## 🚀 Começando

Essas instruções permitirão que você obtenha uma cópia do projeto em operação na sua máquina local para fins de desenvolvimento e teste.

Consulte **[Implantação](#-implantação)** para entender os cuidados antes de usar algo disto fora da sua máquina.

### 📋 Pré-requisitos

[Docker](https://docs.docker.com/get-docker/) com o plugin [Docker Compose](https://docs.docker.com/compose/install/) e as portas abaixo livres:

| Serviço | Porta |
| :--- | :--- |
| Nginx (aplicação) | `8080` |
| WordPress | `8081` |
| phpMyAdmin | `8888` |
| PHP-FPM | `9000` |
| MySQL | `3306` |
| PostgreSQL | `5432` |
| MongoDB | `27017` |

```bash
docker --version && docker compose version
```

### 🔧 Instalação

Clone o repositório:

```bash
git clone https://github.com/luisgazola/ambiente-desenvolvimento-web.git
cd ambiente-desenvolvimento-web
```

Crie o arquivo de ambiente a partir do exemplo e ajuste as senhas:

```bash
cp env-example .env
```

Crie as pastas do código-fonte e dos dados:

```bash
mkdir -p src/{config,controllers,models,public,routes,tests,views,wordpress}
mkdir -p docker/{mysql/mysql-data,postgres/postgres-data,mongodb/mongodb-data}
```

Suba os serviços:

```bash
docker compose up -d
```

Para uma pequena demonstração, crie uma página PHP e abra `http://localhost:8080`:

```bash
echo '<?php phpinfo();' > src/public/index.php
```

O WordPress fica em `http://localhost:8081` e o phpMyAdmin em `http://localhost:8888`.

<details>
<summary><strong>Personalização</strong></summary>

* **Nginx:** [`docker/nginx/nginx.conf`](docker/nginx/nginx.conf) (raiz em `src/public`).
* **PHP:** [`docker/php/Dockerfile`](docker/php/Dockerfile) — extensões PDO, mysqli, pdo_pgsql, mbstring, opcache, bcmath e mongodb, além do WP-CLI.
* **MySQL:** [`docker/mysql/mysql-init/init.sql`](docker/mysql/mysql-init/init.sql), executado na primeira inicialização.
* **PostgreSQL:** [`docker/postgres/postgres-init/init.sql`](docker/postgres/postgres-init/init.sql), executado na primeira inicialização.

</details>

## ⚙️ Executando os testes

O ambiente não tem testes automatizados próprios; a pasta `src/tests` fica reservada para os testes da sua aplicação.

### 🔩 Analise os testes de ponta a ponta

Confirme que todos os contêineres estão de pé e que cada banco responde, para ter certeza de que a pilha inteira subiu corretamente:

```bash
docker compose ps
docker compose exec mysql mysqladmin ping -u root -p
docker compose exec postgres pg_isready
docker compose exec php php -m
```

### ⌨️ E testes de estilo de codificação

Valide a sintaxe do `docker-compose.yml` e da configuração do Nginx antes de subir mudanças:

```bash
docker compose config --quiet
docker compose exec nginx nginx -t
```

## 📦 Implantação

Este repositório não foi feito para produção. Para publicar uma aplicação criada aqui, desative a exibição de erros do PHP, troque todas as senhas do `.env`, não exponha as portas dos bancos nem o phpMyAdmin e use imagens com versões suportadas.

Para parar o ambiente: `docker compose down` (os dados ficam em `docker/*/*-data`).

## 🛠️ Construído com

* [Docker Compose](https://docs.docker.com/compose/) - Orquestração dos serviços
* [Nginx 1.24](https://nginx.org/) - Servidor web
* [PHP 8.0-FPM](https://www.php.net/) + [WP-CLI](https://wp-cli.org/) - Execução PHP
* [MySQL 8.0](https://www.mysql.com/), [PostgreSQL 16](https://www.postgresql.org/) e [MongoDB 4.4](https://www.mongodb.com/) - Bancos de dados
* [phpMyAdmin 5.2](https://www.phpmyadmin.net/) - Administração do MySQL
* [WordPress 6.4](https://wordpress.org/) - CMS

## 🖇️ Colaborando

Por favor, leia o [CONTRIBUTING.md](CONTRIBUTING.md) para obter detalhes sobre o nosso código de conduta e o processo para nos enviar pull requests. Para mudanças grandes, abra uma issue antes.

## 📌 Versão

Nós usamos [SemVer](https://semver.org/lang/pt-BR/) para controle de versão. Para as versões disponíveis, observe as [tags neste repositório](https://github.com/luisgazola/ambiente-desenvolvimento-web/tags).

## ✒️ Autores

* **Luís Fernando Gazola** - *Trabalho inicial* - [luisgazola](https://github.com/luisgazola)

Você também pode ver a lista de todos os [colaboradores](https://github.com/luisgazola/ambiente-desenvolvimento-web/graphs/contributors) que participaram deste projeto.

## 📄 Licença

Este projeto está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🎁 Expressões de gratidão

* Deixe uma ⭐ no repositório;
* Conte a outras pessoas sobre este projeto 📢;
* Convide alguém da equipe para um café ☕;
* Um agradecimento publicamente 🫂.

---

<p align="center">
  ⌨️ com ❤️ por <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>

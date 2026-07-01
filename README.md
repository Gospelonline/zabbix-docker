# Zabbix Docker

Projeto para implantação do Zabbix 7.4 utilizando Docker Compose.

## Requisitos

- Docker
- Docker Compose
- MariaDB

## Instalação

Clone o projeto:

```bash
git clone https://github.com/Goslpelonline/zabbix-docker.git
```

Crie o arquivo `.env`:

```bash
cp .env.example .env
```

Edite as senhas.

Suba os containers:

```bash
docker compose up -d
```

Acesse:

```
http://IP:8080
```

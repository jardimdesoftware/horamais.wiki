# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

Este documento descreve o processo completo para configurar e executar o ambiente do projeto utilizando Docker e Docker Compose. Ele inclui a construção de containers para o frontend (Next.js), backend (.NET) e um proxy reverso (Nginx).

## 📦 Pré-requisitos

Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- Docker
- Docker Compose
- Git (opcional, para clonar o projeto)

## 2. Estrutura do Projeto

```
horas-discentes/
├── .env                          
├── docker-compose.yml
├── Back/
│   ├── Back.csproj
│   └── Dockerfile
├── front/
│   ├── package.json
│   └── Dockerfile
├── db/
│   └── Dockerfile
└── nginx/
    ├── nginx.conf                 # Configuração global do Nginx
    └── certbot/                   # Pasta para configurações e dados do Certbot
        ├── default-ssl.conf       # Configuração Nginx para HTTPS e proxy
        ├── ssl-dhparams.pem       # Parâmetros DH (gerado via OpenSSL)
        ├── options-ssl-nginx.conf # Opções SSL do Let's Encrypt (vazio inicialmente)
        ├── certbot-data/          # Volume para armazenamento de certificados
        └── www/                   # Volume para desafios de domínio do Certbot
```

---

## 🌐 Dockerfile Frontend

Configuração do dockerfile para imagem do frontend

```dockerfile
# Etapa de build
FROM node:22-alpine AS builder

WORKDIR /app

# Versionamento
ARG VERSION=dev
ARG REVISION=local
ARG BUILDTIME=dev

# Variáveis públicas (entram no bundle do cliente)
ARG NEXT_PUBLIC_API_URL
ARG NEXT_PUBLIC_VERSION
ARG NEXT_PUBLIC_REVISION
ARG NEXT_PUBLIC_BUILDTIME

# Exporta para o ambiente do build antes do build do Next
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_VERSION=${NEXT_PUBLIC_VERSION:-$VERSION}
ENV NEXT_PUBLIC_REVISION=${NEXT_PUBLIC_REVISION:-$REVISION}
ENV NEXT_PUBLIC_BUILDTIME=${NEXT_PUBLIC_BUILDTIME:-$BUILDTIME}

# Dependências e build
COPY package*.json ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build

# Etapa de produção
FROM node:22-alpine AS production

WORKDIR /app

# Atualiza pacotes do sistema para corrigir CVEs (ex: zlib CVE-2026-22184)
RUN apk upgrade --no-cache

ENV NODE_ENV=production

# Reexporta info de versionamento (opcional; bundle já contém os valores)
ARG VERSION=dev
ARG REVISION=local
ARG BUILDTIME=dev
ENV NEXT_PUBLIC_VERSION=$VERSION
ENV NEXT_PUBLIC_REVISION=$REVISION
ENV NEXT_PUBLIC_BUILDTIME=$BUILDTIME

# Copia artefatos
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000
CMD ["npm", "start"]
```
## 🌐 Dockerfile Backend

Configuração do dockerfile para imagem do backend

```dockerfile
# Etapa 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

COPY . /src/

WORKDIR /src/Back.API

RUN dotnet restore "Back.sln"

RUN dotnet publish "Back.API.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Etapa 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0

WORKDIR /app

RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

# Versionamento no runtime
ARG VERSION=dev
ENV APP_VERSION=$VERSION

COPY --from=build /app/publish .

ENTRYPOINT ["dotnet", "Back.API.dll"]
```
## 🔑 Variáveis de Ambiente

Antes de executar qualquer compose, crie um arquivo `.env` baseado no `.env.example`:

### ✅ Variáveis Necessárias

| Variável | Descrição |
|----------|-----------|
| `PORT_MACHINE_FRONTEND` | Porta exposta para o frontend (ex: `3000`) |
| `PORT_MACHINE_BACKEND` | Porta exposta para o backend (ex: `5000`) |
| `PORT_MACHINE_DB` | Porta exposta para o PostgreSQL (ex: `5432`) |
| `POSTGRES_USER` | Usuário do banco de dados |
| `POSTGRES_PASSWORD` | Senha do banco de dados |
| `POSTGRES_DB` | Nome do banco de dados |
| `DATABASE_URL` | String de conexão completa com o PostgreSQL |
| `JWT__Key` | Chave secreta JWT (mínimo 32 caracteres) |
| `JWT__Issuer` | Issuer do token JWT |
| `JWT__Audience` | Audience do token JWT |
| `ADMIN_EMAIL` | E-mail do admin padrão criado no primeiro boot |
| `ADMIN_PASSWORD` | Senha do admin padrão |
| `EMAIL__Remetente` | E-mail remetente (SMTP) |
| `EMAIL__Senha` | Senha do e-mail remetente |
| `EMAIL__Smtp` | Servidor SMTP (ex: `smtp.gmail.com`) |
| `EMAIL__Porta` | Porta SMTP (ex: `587`) |
| `MINIO_ROOT_USER` | Usuário do MinIO |
| `MINIO_ROOT_PASSWORD` | Senha do MinIO (mínimo 8 caracteres) |
| `NEXT_PUBLIC_API_URL` | URL da API usada pelo frontend |
| `NEXTAUTH_SECRET` | Chave secreta do NextAuth.js |
| `NEXTAUTH_URL` | URL base da aplicação para o NextAuth.js |## ⚙️ Configuração do Docker Compose

## 🚀 Executando o Projeto

Escolha o ambiente adequado para sua necessidade:

---

### 🛠️ Dev — Backend em Docker, Frontend local

Use quando quiser hot reload no frontend com `npm run dev`. Sobe apenas backend, PostgreSQL e MinIO via Docker.

```bash
docker compose -f docker-compose.dev.yml --env-file .env up --build
```

Em seguida, em outro terminal:

```bash
cd front
npm install
npm run dev
```

Serviços disponíveis:

| Serviço | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:5000 |
| MinIO Console | http://localhost:9001 |
| PostgreSQL | `localhost:5432` |

---

### 💻 Local — Stack completa em Docker (sem Nginx)

Use para testar o ambiente completo containerizado localmente, sem precisar de SSL ou Nginx.

```bash
docker compose -f docker-compose.local.yml --env-file .env up --build
```

Serviços disponíveis:

| Serviço | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:5000 |
| MinIO Console | http://localhost:9001 |
| PostgreSQL | `localhost:5432` |

---

### 🌐 Produção — Imagens do GHCR com Nginx e Certbot

Use em servidor com domínio configurado. As imagens são puxadas do GitHub Container Registry (GHCR) — não há build local.

> **Atenção:** Realize o login no GHCR antes de subir.

```bash
echo <SEU_TOKEN> | docker login ghcr.io -u <SEU_USUARIO_GITHUB> --password-stdin
```

Substitua:
- `<SEU_TOKEN>` por um Personal Access Token (PAT) com os escopos `write:packages`, `read:packages` e `repo`
- `<SEU_USUARIO_GITHUB>` pelo seu usuário do GitHub

Se funcionar corretamente, você verá:

```text
Login Succeeded
```

Em seguida:

```bash
docker compose -f docker-compose.yml --env-file .env up -d
```

Para parar qualquer ambiente:

```bash
docker compose -f <arquivo> --env-file .env down
```
## 🔔 Usuário de teste

Ao rodar o backend e o banco pela primeira vez, as seeds e as migrations vão executar. Nisso, configuramos um usuário que podemos usar para (e apenas para) logar e cadastrar os outros usuários que poderão acessar a plataforma (Admins, Coordenadores, Docentes).

- **E-mail:** admin@docente.ifpe.edu.br
- **Senha:** Admin@1234

> **Obs.:** Caso acesse o banco, perceberá que a senha é um hash. Não se assuste, é isso mesmo. Usamos o bcrypt, mas a senha continua sendo a mesma.

## ☑️ Conclusão

Após a conclusão, os serviços estarão disponíveis em:

- 🌐 **Frontend:** http://localhost:3000
- 🧠 **API:** http://localhost:5000/api/(endpoints)
- 📄 **Swagger/OpenAPI** (se estiver em ambiente de desenvolvimento): http://localhost:5000/swagger/index.html
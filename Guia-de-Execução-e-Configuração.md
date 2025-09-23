# Guia de Execução e Configuração com Docker e Docker Compose

Este guia mostra como configurar e executar o projeto **Horas Discentes** localmente utilizando Docker e Docker Compose com os arquivos reais do projeto.

---

## 1. Requisitos do Sistema

### 1.1. Requisitos de Software

* **Docker** versão 24.x ou superior
* **Docker Compose** versão 2.x ou superior
* **Git** (opcional, para clonar o projeto)

### 1.2. Requisitos de Hardware

* **CPU** com suporte à virtualização
* **Memória RAM**: 4 GB mínimo (8 GB recomendado)
* **Armazenamento**: 5 GB livres

---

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

### 2.1 Front/Dockerfile

```
# Etapa 1: Build
# Etapa de build
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Etapa de produção
FROM node:22-alpine AS production
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["npm", "start"]

```

### 2.2 Back/Dockerfile

```
# Etapa 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY ./ /src/Back

WORKDIR /src/Back/Back.API

RUN dotnet restore "Back.sln"

RUN dotnet publish "Back.API.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Etapa 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/publish .

ENTRYPOINT ["dotnet", "Back.API.dll"]
```
### 2.3 docker.compose.yml

```
services:
  nginx:
    image: nginx:latest
    container_name: horas-discentes-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/certbot/default-ssl.conf:/etc/nginx/conf.d/default.conf:ro
      - ./nginx/certbot/certbot-data:/etc/letsencrypt
      - ./nginx/certbot/www:/var/www/certbot
      - ./nginx/certbot/ssl-dhparams.pem:/etc/letsencrypt/ssl-dhparams.pem:ro
      - ./nginx/certbot/options-ssl-nginx.conf:/etc/letsencrypt/options-ssl-nginx.conf:ro
    networks:
      - rede-back
      - rede-front
    depends_on:
      - frontend
      - backend
    restart: unless-stopped

  certbot:
    image: certbot/certbot
    container_name: horas-discentes-certbot
    volumes:
      - ./nginx/certbot/certbot-data:/etc/letsencrypt
      - ./nginx/certbot/www:/var/www/certbot
    command: renew --webroot --webroot-path=/var/www/certbot --email ingrid.lauanne@gmail.com --agree-tos --no-eff-email -d horamais.site -d www.horamais.site
    networks:
      - rede-front

  frontend:
    build:
      context: ./front
      dockerfile: Dockerfile
    ports:
      - "${PORT_MACHINE_FRONTEND}:3000"
    environment:
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
      - NEXTAUTH_URL=${NEXTAUTH_URL}
    networks:
      - rede-front
    depends_on:
      - backend

  backend:
    build:
      context: ./Back
      dockerfile: Dockerfile
    ports:
      - "${PORT_MACHINE_BACKEND}:5000"
    environment:
      - ASPNETCORE_URLS=http://+:5000
      - ConnectionStrings__DefaultConnection=${DATABASE_URL}
    volumes:
      - backend_data_protection_keys:/root/.aspnet/DataProtection-Keys
    networks:
      - rede-back
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:15
    container_name: horas-discentes-db
    ports:
      - "${PORT_MACHINE_DB}:5432"
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - rede-back
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
  backend_data_protection_keys:

networks:
  rede-back:
  rede-front:
```
### 2.4 .env

```
# Portas mapeadas para o host
PORT_MACHINE_FRONTEND=3000
PORT_MACHINE_BACKEND=5000
PORT_MACHINE_DB=5432

# Banco de dados
POSTGRES_USER=postgres
POSTGRES_PASSWORD=91188982
POSTGRES_DB=horas_discentes_db
DATABASE_URL=Host=db;Port=5432;Database=horas_discentes_db;Username=horas_discentes_user;Password=senha_segura

# URL usada pelo front para se conectar ao back
NEXT_URL=http://backend:5000

# Chave secreta para NextAuth.js
NEXTAUTH_SECRET=UHVh+fJRvpTANrq3XxcD+ZXhD/usr1WD74v7xHGe5eo=

# URL base para NextAuth.js
NEXTAUTH_URL=https://horamais.site

```
### 2.5 Configuração Nginx (**nginx/certbot/default-ssl.conf**)

```
# nginx/certbot/default-ssl.conf
server {
    listen 80;
    server_name horamais.site www.horamais.site;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name horamais.site www.horamais.site;

    ssl_certificate /etc/letsencrypt/live/horamais.site/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/horamais.site/privkey.pem;

    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location /api/auth/ {
        proxy_pass http://frontend:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /api/ {
        proxy_pass http://backend:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location / {
        proxy_pass http://frontend:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
### 2.6 Arquivo de Configuração Nginx para Desafio Temporário (**nginx/certbot/default-challenge.conf**)

```
# nginx/certbot/default-challenge.conf
server {
    listen 80;
    server_name horamais.site www.horamais.site;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 404; # Retorna 404 para outras requisições HTTP durante o desafio
    }
}
```
---

## 3. Executando o Projeto

### 1. Preparação dos Arquivos:
   
* Crie o arquivo **.env** na raiz do projeto com as variáveis de ambientes necessárias (ver seção 2.4).
* Crie a pasta **nginx/certbot** dentro da pasta **nginx/**.
* Dentro de **nginx/certbot**, crie os subdiretórios **www/** e **certbot-data/**.
* Crie o arquivo **nginx/certbot/default-ssl.conf** (ver seção 2.5).
* Crie o arquivo **nginx/certbot/default-challenge.conf** (ver seção 2.6).
* Crie o arquivo **nginx/certbot/options-ssl-nginx.conf** vazio.
* Gere os parâmetros Diffie-Hellman (DH):
```bash
openssl dhparam -out nginx/certbot/ssl-dhparams.pem 2048
```
### 2. Obtenção Inicial do Certificado SSL (Primeira Vez):

Esta etapa é crucial para a validação do domínio e obter os certificados.

#### 2.1. Ajuste Temporário do **docker-compose.yml** para o Desafio:

Edite o **docker-compose.yml** e, no serviço **nginx**, substitua temporariamente o volume de **default-ssl.conf** para **default-challenge.conf** e remova temporariamente as d**ependências depends_on: frontend** e **depends_on: backend.** Também comente as linhas de **ssl_dhparams.pem** e **options-ssl-nginx.conf** no volume do Nginx.

```
nginx:
    # ...
    volumes:
      - ./nginx/certbot/default-challenge.conf:/etc/nginx/conf.d/default.conf:ro
      # ... (comentar as outras linhas de volumes de SSL)
    # ...
    # depends_on: # Comente ou remova temporariamente
    #   - frontend
    #   - backend

```

#### 2.2 Pare e Inicie Apenas o Nginx (para o Desafio):

Abra o terminal na raiz do projeto e execute: 
```bash
docker-compose down # Para garantir que não há conflitos
docker-compose up -d nginx # Sobe apenas o Nginx com a configuração de desafio
```


#### 2.3. Execute o Certbot: 
```bash
docker-compose run --rm certbot # Roda o Certbot para obter o certificado
```
Se bem-sucedido, os certificados serão salvos em nginx/certbot/certbot-data/live/horamais.site/.

### 3. Execução Completa do Projeto com SSL: 

Após o sucesso na obtenção do certificado: 

#### 3.1. Restaure o **docker-compose.yml**:
Edite o docker-compose.yml novamente, restaurando as configurações do serviço nginx para usar o default-ssl.conf e incluindo todas as dependências e volumes SSL que foram comentados/removidos no passo 2.1.

#### 3.2. Suba a Aplicação Completa: 

```bash
docker-compose down # Para parar o Nginx temporário
docker-compose up --build -d # Sobe toda a aplicação com a nova configuração SSL
```

#### 3.3. Verifique o status: 

```bash
docker ps
```

#### 3.4. Acesse a aplicação no navegador: 

- Frontend: https://horamais.app

🔑 Credenciais de acesso inicial

Após a primeira execução, você poderá acessar o sistema com o usuário administrador padrão:

- Login: admin@horamais.app
- Senha: Senha@123

## 4. Configurando a Renovação Automática do SSL

Cerificados Let's Encrypt são válidos por 90 dias e precisam ser renovados. Para automatizar esse processo:

### 1. Ajuste o comando Certbot no **docker-compose.yml**: 

Remova a flag --force-renewal do comando do serviço certbot, deixando-o assim:

```bash
certbot:
    # ...
    command: renew --webroot --webroot-path=/var/www/certbot --email ${CERTBOT_EMAIL} --agree-tos --no-eff-email -d horamais.site -d www.horamais.site
```

### 2. Adicione um Cron Job na sua VM: 

```bash
sudo crontab -e
```

- Escolha o editor nano se for solicitado. Adicione a seguinte linha no final do arquivo: 

```bash
0 0 * * * cd /home/azureuser/horas-discentes && sudo docker-compose run --rm certbot renew && sudo docker-compose kill -s SIGHUP nginx
```bash

- Este comando será executado à meia-noite todos os dias, verificará e renovará certificados que estiverem próximos de expirar e recarregará a configuração do Nginx para usar os novos certificados sem derrubar o serviço.

## 5. Encerrando a Execução

- Para parar os containers: 
```bash
docker-compose down
```

- Para parar e remover volumes e redes:
```bash
docker-compose down -v
```

## 6. Integração entre Componentes

O frontend se comunica com o backend via **https://horamais.site**. O Nginx atua como um proxy reverso HTTPS, direcionando as requisições para o frontend na porta 3000 (para o site e rotas /api/auth/) e para o backend na porta 5000 (para outras rotas /api/). O backend acessa o banco PostgreSQL via string de conexão DATABASE_URL. Todos os serviços rodam dentro das redes internas do Docker (rede-back e rede-front), garantindo comunicação segura e isolada entre os containers.

---

## 7. Publicação e Segurança

As imagens Docker do projeto são publicadas automaticamente no **GitHub Container Registry (GHCR)** por meio da esteira de integração contínua (CI/CD) configurada no GitHub Actions.

O fluxo realiza:

- ✅ Lint automático no frontend (`npm run lint`)
- ✅ Build automatizado das imagens Docker (frontend e backend)
- ✅ Análise de vulnerabilidades com **Docker Scout**
- ✅ Push automático das imagens para:
  - `ghcr.io/ifpebj-ti/horas-discentes-frontend`
  - `ghcr.io/ifpebj-ti/horas-discentes-backend`

## 7. Verificação de segurança (NGC)

Durante o processo de CI, cada imagem é escaneada com o seguinte comando:

```bash
docker scout cves --only-severity critical --exit-code 1 nome-da-imagem
```

## 8. CI/CD via GitHub Actions

O projeto utiliza um fluxo de CI/CD dividido em dois jobs principais:

### Frontend CI/CD
- Instala dependências do diretório `front/`
- Executa `npm run lint`
- Builda a imagem Docker do frontend
- Escaneia a imagem com **Docker Scout**
- Publica a imagem no GHCR em:
  - `ghcr.io/ifpebj-ti/horas-discentes-frontend:latest`

### Backend CI/CD
- Restaura dependências do projeto .NET no diretório `Back/`
- Builda a imagem Docker do backend
- Escaneia a imagem com **Docker Scout**
- Publica a imagem no GHCR em:
  - `ghcr.io/ifpebj-ti/horas-discentes-backend:latest`

A esteira de CI/CD é acionada automaticamente em:
- Commits na branch `main`
- Pull Requests que alterem os diretórios `front/` ou `Back/`

Acompanhe as execuções na aba [Actions](https://github.com/ifpebj-ti/horas-discentes/actions) do repositório.

---

## 9. Conclusão

Com Docker, Docker Compose e GitHub Actions, o projeto **Horas Discentes** é executado em um ambiente isolado, seguro e automatizado.  

O uso de CI/CD garante que cada nova modificação passe por:
- Validação de código (`lint`)
- Build de imagens Docker
- Análise de vulnerabilidades críticas (NGC)
- Publicação das imagens no **GitHub Container Registry (GHCR)**

Isso proporciona um fluxo moderno de desenvolvimento, que facilita testes, colaboração em equipe e a futura implantação em ambientes de produção.

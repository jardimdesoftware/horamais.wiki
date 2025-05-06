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
/
├── docker-compose.yml
├── Back/
│   ├── Back.csproj
│   └── Dockerfile
├── front/
│   ├── package.json
│   └── Dockerfile
├── db/
│   └── Dockerfile
```

---

### 2.1 Front/Dockerfile

```
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["npm", "start"]
```

## 2.2 Back/Dockerfile

```
# Stage de build 
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
RUN echo "Conteúdo de /src antes da cópia do Back:"
RUN ls -al /src
COPY Back/Back.csproj ./Back/
WORKDIR /src/Back
RUN dotnet restore "Back.csproj"
COPY Back/. ./
RUN dotnet build "Back.csproj" -c Release -o /app/build
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS publish
WORKDIR /app
COPY --from=build /app/build .
EXPOSE 5000
ENTRYPOINT ["dotnet", "Back.dll"]
```

## 2.3 db/Dockerfile

```
FROM postgres:15-alpine

ENV POSTGRES_USER=horas_discentes_user
ENV POSTGRES_PASSWORD=senha_segura
ENV POSTGRES_DB=horas_discentes_db

EXPOSE 5432
```

## 2.4 docker.compose.yml

```
version: '3.8'
services:
  frontend:
    build:
      context: ./front
      dockerfile: Dockerfile
    image: horas-discentes_frontend:latest  
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_BACKEND_URL: "http://backend:5000"
    depends_on:
      - backend
      - db
    networks:
      - app-network
  backend:
    build:
      context: .
      dockerfile: ./Back/Dockerfile
    image: horas-discentes_backend:latest   
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: "postgresql://horas_discentes_user:senha_segura@db:5432/horas_discentes_db"
      ASPNETCORE_URLS: http://+:5000
    depends_on:
      - db
    networks:
      - app-network
  db:
    build:
      context: ./db
      dockerfile: Dockerfile
    image: horas-discentes_db:latest        
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: horas_discentes_user
      POSTGRES_PASSWORD: senha_segura
      POSTGRES_DB: horas_discentes_db
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - app-network
networks:
  app-network:
    driver: bridge
volumes:
  db_data:
```

---

## 3. Executando o Projeto

1. Abra o terminal na raiz do projeto (onde está o `docker-compose.yml`)
2. Execute o comando:

```bash
docker-compose up --build -d
```

* `--build`: reconstrói as imagens caso haja mudanças nos Dockerfiles
* `-d`: modo detached (executa em segundo plano)

3. Verifique se os containers estão em execução:

```bash
docker ps
```

4. Acesse a aplicação no navegador:

* Frontend: [http://localhost:3000/](http://localhost:3000)
* Backend: [http://localhost:5000/](http://localhost:5000) (consumido pelo frontend)

---

## 4. Encerrando a Execução

Para parar os containers:

```bash
docker-compose down
```

Para parar **e remover volumes e redes**:

```bash
docker-compose down -v
```

---

## 5. Integração entre os Componentes

O frontend se comunica com o backend via `NEXT_PUBLIC_BACKEND_URL`. Esse backend acessa o banco PostgreSQL via string de conexão no `DATABASE_URL`. Todos os serviços rodam dentro da mesma `app-network`, garantindo comunicação interna entre os containers.

---

## 6. Publicação e Segurança

As imagens Docker do projeto são publicadas automaticamente no **GitHub Container Registry (GHCR)** por meio da esteira de integração contínua (CI/CD) configurada no GitHub Actions.

O fluxo realiza:

- ✅ Lint automático no frontend (`npm run lint`)
- ✅ Build automatizado das imagens Docker (frontend e backend)
- ✅ Análise de vulnerabilidades com **Docker Scout**
- ✅ Push automático das imagens para:
  - `ghcr.io/ifpebj-ti/horas-discentes-frontend`
  - `ghcr.io/ifpebj-ti/horas-discentes-backend`

### 🔒 Verificação de segurança (NGC)

Durante o processo de CI, cada imagem é escaneada com o seguinte comando:

```bash
docker scout cves --only-severity critical --exit-code 1 nome-da-imagem

## 11. CI/CD via GitHub Actions

O projeto utiliza um fluxo de CI/CD dividido em dois jobs principais:

### 🔧 Frontend CI/CD
- Instala dependências do diretório `front/`
- Executa `npm run lint`
- Builda a imagem Docker do frontend
- Escaneia a imagem com **Docker Scout**
- Publica a imagem no GHCR em:
  - `ghcr.io/ifpebj-ti/horas-discentes-frontend:latest`

### 🔧 Backend CI/CD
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

## 7. Conclusão

Com Docker, Docker Compose e GitHub Actions, o projeto **Horas Discentes** é executado em um ambiente isolado, seguro e automatizado.  

O uso de CI/CD garante que cada nova modificação passe por:
- Validação de código (`lint`)
- Build de imagens Docker
- Análise de vulnerabilidades críticas (NGC)
- Publicação das imagens no **GitHub Container Registry (GHCR)**

Isso proporciona um fluxo moderno de desenvolvimento, que facilita testes, colaboração em equipe e a futura implantação em ambientes de produção.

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

## 3. docker-compose.yml

```yaml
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

## 4. Dockerfile do Backend (`Back/Dockerfile`)

```dockerfile
# Stage de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["Back/Back.csproj", "Back/"]
RUN dotnet restore "Back/Back.csproj"
COPY . .
WORKDIR "/src/Back"
RUN dotnet build "Back.csproj" -c Release -o /app/build

# Stage de publicação
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS publish
WORKDIR /app
COPY --from=build /app/build ./
ENTRYPOINT ["dotnet", "Back.dll"]
```

---

## 5. Dockerfile do Frontend (`front/Dockerfile`)

```dockerfile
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
RUN npm install --production
RUN echo "Conteúdo de /app na etapa de produção:"
RUN ls -al /app
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 6. Dockerfile do Banco de Dados (`db/Dockerfile`)

```dockerfile
FROM postgres:15-alpine

ENV POSTGRES_USER=horas_discentes_user
ENV POSTGRES_PASSWORD=senha_segura
ENV POSTGRES_DB=horas_discentes_db

EXPOSE 5432
```

---

## 7. Executando o Projeto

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

## 8. Encerrando a Execução

Para parar os containers:

```bash
docker-compose down
```

Para parar **e remover volumes e redes**:

```bash
docker-compose down -v
```

---

## 9. Integração entre os Componentes

O frontend se comunica com o backend via `NEXT_PUBLIC_BACKEND_URL`. Esse backend acessa o banco PostgreSQL via string de conexão no `DATABASE_URL`. Todos os serviços rodam dentro da mesma `app-network`, garantindo comunicação interna entre os containers.

---

## 10. Publicação e Segurança

As imagens Docker podem ser publicadas no **GitHub Container Registry (GHCR)**. Utilize o **GitHub Actions** para automatizar esse processo e aplicar ferramentas como o **Docker Scout** para análise de vulnerabilidades.

---

## 11. Conclusão

Com Docker e Docker Compose, você tem um ambiente isolado e consistente para desenvolver, testar e executar o sistema Horas Discentes. Isso facilita a colaboração, reprodução de bugs e futura implantação.

# 📘 Documento de Arquitetura – Sistema de Registro de Horas Complementares

## 1. Introdução

### 1.1 Objetivo

O objetivo deste documento é descrever a arquitetura do sistema de controle e registro de horas complementares para estudantes do IFPE – Campus Belo Jardim, baseado em uma abordagem modular com princípios de separação de responsabilidades, manutenção e clareza na comunicação entre camadas.

### 1.2 Visão Geral

Este sistema foi projetado para permitir que os alunos registrem atividades complementares, enviem certificados, e acompanhem o processo de aprovação realizado pela secretaria e coordenação. O backend é desenvolvido em **.NET 8 (MVC padrão)**, e o frontend utiliza **Next.js com TypeScript**, com comunicação via API RESTful e notificações automatizadas por email.

---

## 2. Arquitetura Utilizada

### 2.1 Organização Geral

A aplicação segue uma estrutura baseada em camadas bem definidas, mesmo sem a utilização de microsserviços, promovendo separação de interesses e fácil manutenção:

- **Controllers**: controladores HTTP que recebem as requisições.
- **Models**: modelos de domínio e de persistência.
- **Data**: camada de persistência com `ApplicationDbContext` e `Migrations`.
- **DTOs**: transferência de dados entre camadas.
- **Profiles**: mapeamento entre entidades e DTOs com AutoMapper.
- **Program.cs / appsettings.json**: configuração geral da aplicação.

---

## 3. Componentes Principais

### 3.1 Frontend (Next.js)

A interface web foi construída em Next.js com TypeScript, responsável por:
- Coleta de dados dos alunos.
- Visualização de status.
- Envio de certificados.
- Comunicação via API com o backend.

### 3.2 Backend (.NET 8 MVC)

A aplicação backend é baseada na arquitetura MVC tradicional, utilizando:
- Controllers para orquestrar a comunicação entre o frontend e os serviços internos.
- Entity Framework para persistência de dados no PostgreSQL.
- Serviços para lidar com autenticação, usuários, cursos, turmas e notificações.

### 3.3 Banco de Dados (PostgreSQL)

Base de dados relacional que armazena:
- Usuários, turmas, cursos
- Certificados
- Status de aprovação

### 3.4 Serviço de Email

Utilizado para enviar notificações automatizadas em cada etapa do processo:
- Confirmação de envio
- Aprovação ou reprovação
- Solicitação de assinatura

---

## 4. Diagrama de Contexto

```mermaid
graph TB
    subgraph Externo
        Aluno[Aluno<br/><sub>Pessoa</sub>]
        Secretaria[Secretaria do Curso<br/><sub>Pessoa</sub>]
        Coordenador[Coordenador do Curso<br/><sub>Pessoa</sub>]
        Govbr[Gov.br<br/><sub>Sistema Externo - Assinatura Manual</sub>]
        Email[Serviço de Email<br/>Sistema Externo<sub></sub>]
    end

    Sistema[Sistema de Registro de Horas Complementares<br/>Sistema Web]

    Aluno -- Envia formulário, assina documentos --> Sistema
    Secretaria -- Analisa, aprova/reprova documentos --> Sistema
    Coordenador -- Aprova documentos finais --> Sistema
    Govbr -- Assinatura digital manual (fora do sistema) --> Sistema
    Sistema -- Envia notificações de status por email --> Email
```

### Legenda

- **Aluno**: Envia atividades e acompanha status.
- **Secretaria**: Analisa e aprova/reprova documentos.
- **Coordenador**: Aprova documentos finais.
- **Gov.br**: Assinatura digital fora do sistema.
- **Email**: Serviço externo para envio de notificações.
- **Sistema**: Plataforma web central.

---

## 5. Diagrama de Container

```mermaid
graph TD
    subgraph Frontend
        FE[Next.js React + TypeScript<br/>Interface Web]
    end

    subgraph Backend
        BE[.NET 8 MVC API<br/>C#]
        Auth[Serviço de Autenticação]
        Users[Serviço de Usuários, Cursos e Turmas]
        Mailer[Serviço de Notificações por Email]
    end

    subgraph Infraestrutura
        DB[(PostgreSQL<br/>Banco de Dados)]
        SMTP[SMTP<br/>Servidor de Email]
    end

    FE -- Requisições HTTP --> BE
    BE --> Auth
    BE --> Users
    BE --> Mailer

    Auth -- Autenticação/Autorização --> DB
    Users -- Gerencia estrutura acadêmica --> DB
    Mailer -- Envia emails --> SMTP
```

### Legenda

- **Frontend (Next.js)**: Interface acessível pelos usuários.
- **Backend (.NET 8)**: Lógica do sistema, estruturada em MVC.
- **Auth**: Login e segurança.
- **Users**: Gestão de perfis, turmas e cursos.
- **Mailer**: Notificações por email.
- **PostgreSQL**: Armazenamento de dados.
- **SMTP**: Envio de e-mails.

---

## 6. Diagrama de Fluxo de Dados

```mermaid
sequenceDiagram
    participant Aluno
    participant Frontend
    participant Controller
    participant Service
    participant Repository
    participant Database

    Aluno->>Frontend: Preenche formulário e envia certificado
    Frontend->>Controller: Requisição POST /certificado
    Controller->>Service: Chama método EnviarCertificado()
    Service->>Repository: Salva os dados no banco
    Repository->>Database: INSERT certificado
    Database-->>Repository: Confirmação de inserção
    Repository-->>Service: Retorna status
    Service->>Mailer: Envia e-mail de confirmação
    Service-->>Controller: Retorna status
    Controller-->>Frontend: HTTP 200 OK
    Frontend-->>Aluno: Exibe mensagem de sucesso
```

---

## 7. Conclusão

A arquitetura modular aplicada ao Sistema de Registro de Horas Complementares oferece uma estrutura sólida e organizada, baseada no padrão MVC. Com a separação de responsabilidades bem definida, o sistema garante facilidade de manutenção, testabilidade e escalabilidade futura.


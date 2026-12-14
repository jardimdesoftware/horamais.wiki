# Arquitetura do HoraMais

Revisão: 14/12/2026. Backend .NET 8 em camadas e frontend Next.js com App Router,
React e TypeScript. Os controllers expõem uma API REST; não renderizam views MVC.

```mermaid
flowchart LR
  Pessoa[Aluno, coordenador, administrador ou usuário] --> TLS[Nginx e HTTPS]
  TLS --> Front[Next.js e NextAuth]
  Front --> Google[Google institucional]
  Front --> API[Back.API: HTTP, JWT e autorização]
  API --> App[Back.Application: casos de uso e DTOs]
  App --> Domain[Back.Domain: entidades e contratos]
  API --> Infra[Back.Infrastructure: adaptadores]
  Infra --> Domain
  Infra --> DB[(PostgreSQL 15 e Identity)]
  Infra --> S3[(Garage: anexos S3)]
  Infra --> SMTP[Servidor de e-mail]
```

| Projeto | Responsabilidade |
|---|---|
| Back.Domain | Entidades, regras e interfaces |
| Back.Application | Casos de uso, DTOs, validação e mapeamento |
| Back.Infrastructure | EF Core/Npgsql, repositories, Identity, Google, S3 e e-mail |
| Back.API | Controllers, autenticação, autorização, middleware e composição |
| front | Páginas, formulários, sessão NextAuth e interface por perfil |

A persistência está em Back.Infrastructure/Persistence. PostgreSQL mantém
registros e metadados; Garage mantém os anexos. O backend valida o token Google
e emite JWT. Cada requisição autenticada verifica conta, confirmação de e-mail,
cargo e security_stamp. A autorização de recursos também verifica o vínculo
acadêmico. Alterações administrativas revogam sessões existentes.

Os perfis são ALUNO, COORDENADOR, ADMIN e USUARIO. Secretaria não é um quinto
perfil implementado. Consulte a
[administração de usuários](https://github.com/jardimdesoftware/horamais/blob/main/docs/administracao-usuarios.md).

Docker Compose mantém frontend, backend, PostgreSQL e Garage. Nginx atende
HTTPS na VM. O backend publica apenas no loopback; dados usam rede interna.
Imagens AMD64/ARM64 passam pelos scanners e são implantadas por digest, com
healthcheck e rollback. Veja o
[deploy automático](https://github.com/jardimdesoftware/horamais/blob/main/docs/deploy-automatico.md).

OpenTelemetry exporta métricas HTTP, traces e logs operacionais sanitizados ao
OpenObserve. A ingestão dos três sinais foi confirmada na VM. OpenObserve e
Portainer escutam somente no loopback, com acesso por túnel SSH; não são rotas
públicas da aplicação. Consulte o
[guia de observabilidade](https://github.com/jardimdesoftware/horamais/blob/main/docs/observabilidade.md)
e as [evidências U2](https://github.com/jardimdesoftware/horamais/blob/main/docs/unidade2.md).

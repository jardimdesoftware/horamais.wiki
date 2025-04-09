# Modelo de Documento para Modelagem de Ameaças

## 1. Introdução

Este documento tem como objetivo identificar e classificar ameaças potenciais ao sistema **Horas Discentes**, utilizando as metodologias **STRIDE** e **DREAD**. A modelagem de ameaças é essencial para mitigar riscos e garantir a segurança do sistema. O conteúdo aqui apresentado também segue diretrizes do [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html).


## 2. Identificação dos Componentes do Sistema

Os seguintes componentes do sistema serão analisados:

- **API de Gerenciamento de Horas**: Controla o cadastro, armazenamento e validação de atividades complementares dos discentes.
- **Banco de Dados**: Armazena informações sobre usuários, atividades complementares e status de aprovação.
- **Frontend (Interface Web)**: Interface utilizada pelos alunos e administradores.
- **Usuários do Sistema**:
  - Administrador Geral
  - Administrador do Campus
  - Secretário do Campus
  - Secretário do Curso
  - Coordenador do Curso
  - Aluno

## 3. Análise de Ameaças (STRIDE)

As ameaças foram classificadas conforme a metodologia **STRIDE**, e mapeadas com o **OWASP Top 10 (2021)** quando aplicável:

| Ameaça                        | Descrição | Exemplo de Mitigação | OWASP Top 10 |
|------------------------------|-----------|-----------------------|---------------|
| Spoofing (Falsificação de Identidade) | Acesso não autorizado ao sistema. | Autenticação segura com JWT. | A07: Identification and Authentication Failures |
| Tampering (Alteração de Dados) | Modificação de dados sem permissão. | Logs imutáveis e assinatura digital. | A01: Broken Access Control |
| Repudiation (Repúdio) | Negação de ações realizadas. | Logs auditáveis e assinaturas criptográficas. | A10: Server-Side Request Forgery (SSRF) |
| Information Disclosure (Vazamento de Informação) | Exposição de dados sensíveis. | Helmet.js, checagem de permissões. | A02: Cryptographic Failures |
| Denial of Service (Negativa de Serviço) | Sistema inacessível por sobrecarga. | Rate Limiting. | A08: Software and Data Integrity Failures |
| Elevation of Privilege (Elevação de Privilégio) | Acesso indevido a funções críticas. | RBAC e validações por Role. | A01: Broken Access Control |


### 3.1. API de Gerenciamento de Horas

| Tipo STRIDE | Ameaça | Descrição | Mitigação |
|-------------|--------|-----------|-----------|
| Spoofing | Uso indevido de tokens JWT | Atacante tenta usar token de outro usuário | Integração com ASP.NET Core Identity, validação de tokens com assinatura e expiração, uso de SecurityStamp para revogação |
| Tampering | Manipulação de dados de outros usuários | Requisições maliciosas modificam dados de terceiros | Uso de Claims com Identity, autorização baseada em política ([Authorize(Policy = "...")]) |
| Repudiation | Ações sem log | Usuário nega ter executado determinada ação | ASP.NET Logging + middleware customizado com User.Identity.Name e HttpContext.User.Claims |
| Information Disclosure | Dados sensíveis expostos via endpoint | Informações de outros usuários vazam sem controle | Autorização baseada em escopo/role e checagens explícitas com Identity |
| Denial of Service | Envio de requisições massivas à API | Ataques de sobrecarga (ex. brute-force) | Middleware com RateLimiting, proteção contra brute-force no Identity com LockoutOptions |
| Elevation of Privilege | Usuário tenta acessar funções administrativas | Escalada de privilégios por falhas de controle | Definição e verificação clara de Roles com UserManager.IsInRoleAsync e políticas de autorização robustas |


### 3.2. Banco de Dados

| Tipo STRIDE | Ameaça | Descrição | Mitigação |
|-------------|--------|-----------|-----------|
| Tampering | Injeção SQL | Manipulação de queries para alterar dados | Uso de ORM, prepared statements |
| Information Disclosure | Backup não criptografado | Dados expostos em dumps de backup | Criptografia em repouso |
| Elevation of Privilege | Acesso root ao banco | Falha na separação de privilégios | Princípio de menor privilégio, contas separadas para app/admin |

### 3.3. Frontend

| Tipo STRIDE | Ameaça | Descrição | Mitigação |
|-------------|--------|-----------|-----------|
| Spoofing | Falsificação de sessões | Captura de tokens em ambiente inseguro | HTTPS obrigatório, armazenamento seguro de tokens |
| Information Disclosure | Dados em cache do navegador | Dados sensíveis persistem no cache | Headers HTTP corretos: Cache-Control, Pragma, no-store |
| Tampering | Alteração do frontend via extensão | Modificação de scripts no navegador | CSP (Content Security Policy) e integridade de scripts |


## 4. Avaliação de Riscos (Modelo DREAD)

A pontuação DREAD é feita de acordo com os seguintes critérios (0 a 10):

- **Damage Potential (Dano Potencial)**
- **Reproducibility (Reprodutibilidade)**
- **Exploitability (Explorabilidade)**
- **Affected Users (Usuários Afetados)**
- **Discoverability (Detectabilidade)**

### Avaliação da API com ASP.NET Core Identity

| Ameaça | D | R | E | A | D | Média | Severidade |
|--------|---|---|---|---|---|--------|------------|
| Uso indevido de tokens JWT | 8 | 6 | 4 | 8 | 5 | 6.2 | Média |
| Modificação de dados de terceiros | 7 | 7 | 5 | 8 | 6 | 6.6 | Alta |
| Acesso a dados de outro usuário | 9 | 6 | 6 | 9 | 7 | 7.4 | Alta |
| Acesso administrativo não autorizado | 10 | 4 | 3 | 10 | 6 | 6.6 | Alta |
| Requisições em massa (DoS) | 6 | 7 | 6 | 9 | 5 | 6.6 | Média |

## 5. Recomendações de Mitigação

### 5.1 Armazenamento Seguro de Senhas

Utilizar o **ASP.NET Core Identity**, que aplica **hashing com PBKDF2** por padrão:

```csharp
var passwordHasher = new PasswordHasher<ApplicationUser>();
user.PasswordHash = passwordHasher.HashPassword(user, plainPassword);
```

### 5.2 Proteção contra SQL Injection

Utilizar Entity Framework Core com PostgreSQL (Npgsql) e evitar comandos SQL brutos:

```csharp
var user = await _context.Users.FirstOrDefaultAsync(u => u.Email == inputEmail);
```

### 5.3 Proteção contra XSS

Uso de **DomPurify** para sanitização de entrada:

```typescript
import DOMPurify from 'dompurify';
const cleanInput = DOMPurify.sanitize(userInput);
```

### 5.4 Proteção contra Ataques de Força Bruta

Implementar Rate Limiting no .NET:

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(httpContext =>
        RateLimitPartition.GetFixedWindowLimiter("global", _ => new FixedWindowRateLimiterOptions
        {
            PermitLimit = 100,
            Window = TimeSpan.FromMinutes(15),
            QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
            QueueLimit = 0
        }));
});
```

## 6. Ferramentas de Segurança Utilizadas

| Ferramenta | Tipo | Uso |
|-----------|------|-----|
| **OWASP ZAP** | DAST | Testes dinâmicos de segurança. |
| **SonarQube** | SAST | Análise estática de código. |
| **GitHub Projects** | Gerenciamento | Controle de tarefas e vulnerabilidades. |
| **DomPurify** | Proteção XSS | Sanitização de entradas de usuários. |

### 6.2 Tecnologias e Versões

| Tecnologia/Ferramenta     | Versão  |
|---------------------------|---------|
| ASP.NET Core Identity     | 7.0     |
| Next.js                   | 14      |
| PostgreSQL                | 15      |
| Entity Framework Core     | 7.0     |
| DomPurify                 | 3.0.4   |
| OWASP ZAP                 | 2.12.0  |
| SonarQube                 | 10.x    |

## 7. Confirmação de Leitura e Aprovação

| Nome              | Função no Projeto | Leu e Aprovou  |
|-------------------|-------------------|----------------|
| Erimilson Silva   | Dev Frontend      | Sim            |
| Erison Cavalcante | Dev Backend       | Sim            |
| Ingrid Lauanne    | DevOps            | Sim            |
| Victoria Tibúrcio | PO                | Sim            |

## 8. Conclusão

A modelagem de ameaças do sistema **Horas Discentes**, baseada nas metodologias **STRIDE** e **DREAD**, fornece uma estrutura clara e eficaz para avaliação de riscos. As medidas de mitigação aqui descritas, aplicadas ao stack com **.NET**, **PostgreSQL** e **Next.js**, fortalecem significativamente a segurança geral do sistema.

Este documento deve:

- Ser citado no `README.md` do repositório como parte da documentação técnica.
- Ser revisado a cada trimestre ou sempre que houver mudanças significativas no código ou infraestrutura.
- Ter leitura obrigatória por todos os membros do projeto, especialmente **Devs**, **DevOps** e **POs**.
- Estar em conformidade com os princípios de [Design Seguro da OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html).
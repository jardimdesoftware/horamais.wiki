# 🛡️ Guia de Boas Práticas de Desenvolvimento Seguro – Horas Discentes

## Visão Geral

Este guia estabelece diretrizes de segurança para o desenvolvimento do sistema Horas Discentes, visando proteger dados acadêmicos, garantir integridade das informações e assegurar o uso responsável da plataforma por estudantes, coordenação e secretarias. As práticas aqui descritas seguem os princípios da OWASP e estão alinhadas com os requisitos não funcionais definidos no projeto.

## 1. Autenticação e Autorização

### 1.1 Boas Práticas 

* Utilizar autenticação baseada em JWT(JSON Web Tokens).
* Armazenar senhas com hash seguro (bcrypt).
* Implementar controle de acesso baseado em papéis: 
  - Aluno;
  - Secretaria do Curso; 
  - Coordenador;
  - Secretaria do Campus.
 
* Expirar tokens inativos após tempo pré-definido (ex: 30 minutos).
* Proteger rotas administrativas com autenticação e autorização.

### 1.2 O que evitar

* Senhas armazenadas em texto plano.
* Sessões infinitas sem expiração.
* Falta de verificação de permissões no backend.

## 2. Upload Seguro de Arquivos 

### 2.1 Boas Práticas

* Aceitar apenas arquivos PDF no upload de certificados.
* Verificar tipo MIME real do arquivo no backend.
* Limitar o tamanho dos uploads (ex: máx. 5MB).
* Armazenar os arquivos com nomes aleatórios, sem expor caminhos originais.
* Escanear arquivos com antivírus (opcional via integração).

### 2.2 O que evitar

* Permitir extensões múltiplas (.pdf.exe).
* Permitir execução de arquivos do upload no servidor.

## 3. Validação e Sanitização dos Dados

### 3.1 Boas Práticas 

* Validar todos os dados recebidos do usuário (frontend e backend).
* Sanitizar campos de entrada para prevenir XSS e Injeção SQL/NoSQL.
* Usar bibliotecas seguras para lidar com consultas ao banco (ex: ORM).

### 3.2 O que evitar 

* Confiança cega no que vem do frontend.
* Construção de queries com interpolação direta.

## 4. Criptografia e Proteção de Dados 

### 4.1 Boas Práticas 

* Criptografar senhas com algoritmos robustos (bcrypt, Argon2).
* Utilizar HTTPS obrigatório em todas as comunicações.
* Considerar criptografia de dados sensíveis (como arquivos, tokens ou logs críticos).

## 5. Logs e Auditoria

### 5.1 Boas Práticas

* Registrar ações importantes: login, envio, aprovação e reprovação de certificados.
* Armazenar logs com segurança (sem expor dados sensíveis).
* Incluir data, usuário e IP nas entradas de log.

## 6. Segurança e Frontend 

### 6.1 Boas Práticas 

* Utilizar CSP (Content Security Policy) para prevenir XSS.
* Implementar feedback claro ao usuário (ex: sucesso/falha em formulários).
* Esconder informações sensíveis no frontend (ex: tokens, IDs internos).

## 7. Proteções contra Ataques Comuns

### 7. Boas práticas específicas para a stack

| Tecnologia/Ferramenta         | Boas Práticas de Segurança                                                                 |
|------------------------------|---------------------------------------------------------------------------------------------|
| **ASP.NET Core Identity**     | - Usar hashing com PBKDF2 para senhas (já aplicado)<br>- Lockout em tentativas de login<br>- JWT com expiração e SecurityStamp |
| **Entity Framework Core**     | - Uso exclusivo de LINQ / queries parametrizadas<br>- Evitar `FromSqlRaw` com concatenação |
| **PostgreSQL**                | - Criptografia de backups<br>- Conexões seguras (SSL)<br>- Princípio do menor privilégio |
| **Next.js**                   | - Sanitização de inputs com DomPurify<br>- Headers seguros (Helmet, CSP)<br>- Evitar renderização insegura (`dangerouslySetInnerHTML`) |
| **DomPurify**                 | - Usar sempre que houver entrada do usuário no frontend                                    |
| **Rate Limiting Middleware (.NET)** | - Implementar proteção contra DoS e brute-force com `AddRateLimiter` e `LockoutOptions`      |
| **OWASP ZAP**                 | - Realizar varreduras DAST periódicas<br>- Automatizar em pipelines quando possível        |
| **SonarQube**                 | - Integrar análise SAST no CI/CD<br>- Monitorar vulnerabilidades e code smells             |

## 8. Testes de Segurança 

### 8.1 Boas Práticas

* Automatizar testes básicos de segurança via CI (ex: npm audit, dotnet analyzers).
* Realizar testes manuais de:
  - Permissões quebradas (ex: alunos acessando admin).
  - Submissão de dados inválidos.
  - Upload de arquivos maliciosos.
* Adotar ferramentas de análise estática e auditoria periódica.

## 9. Manutenção e Atualizações 

### 9.1 Boas Práticas 

* Atualizar dependências com frequência (usar npm audit fix, dotnet outdated).
* Realizar revisões de código (code review) focadas também em segurança.
* Documentar processos de build, deploy e rollback.

## 10. Cultura de Segurança na Equipe

* Incentivar todos os membros da equipe a pensar em segurança desde o início.
* Discutir ameaças e soluções em reuniões de sprint.
* Compartilhar conhecimento sobre vulnerabilidades comuns.

## 11. Conclusão

Este guia serve como base para garantir que o desenvolvimento do sistema Horas Discentes seja seguro, confiável e mantenha a integridade dos dados dos usuários. A aplicação dessas práticas protegerá a privacidade dos estudantes, evitará falhas críticas e garantirá a conformidade com as exigências acadêmicas.



























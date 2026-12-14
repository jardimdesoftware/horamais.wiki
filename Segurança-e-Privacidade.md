# Segurança e privacidade

Revisão técnica: 14/12/2026. Descreve controles existentes; não substitui uma
política institucional de privacidade.

O sistema mantém nome, e-mail institucional, matrícula, curso/turma, cargo,
atividades, horas e anexos. Coordenadores possuem portaria e DOU. Identity
mantém identificadores, cargos e dados de autenticação. PostgreSQL guarda os
registros; Garage guarda os anexos; Google é usado no acesso institucional.

Controles: HTTPS; serviços de dados internos; validação do Google e JWT;
verificação de conta/cargo/security_stamp; autorização por vínculo acadêmico;
suspensão e revogação de sessões; limite nas rotas de autenticação; proteção do
último ADMIN; segredos por ambiente; scanners de código e imagens no CI.

A conta ACME exposta foi desativada em 13/12; a conta atual da VM é diferente.
A correção do Git e o scanner de chaves estão na PR #558. Logs locais existentes
devem ser tratados como restritos. A exportação OTLP usa um logger operacional
isolado e permite somente método, template da rota, status e duração. Traces
removem URL completa, query, identidade e cabeçalhos. A verificação na VM
confirmou ingestão de logs/traces sem o marcador sintético da query. OpenObserve
tem retenção de sete dias e acesso privado; isso não define a retenção dos dados
acadêmicos. O gate também bloqueia `.env` versionado, preservando `.env.example`.

Pendências institucionais: formalizar responsáveis e canal de contato;
finalidades/fundamentos de tratamento; retenção e descarte de dados/anexos e
backups; atendimento a titulares; resposta a incidentes e revisão de acessos.
Essas decisões não foram presumidas a partir do código. Suspender conta
preserva dados e não equivale à exclusão.

Use contas e comprovantes sintéticos em demonstrações. Não publique anexos
reais, listas de alunos, e-mails, tokens ou credenciais em evidências.

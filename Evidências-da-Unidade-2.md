# Evidências da Unidade 2

Atualização: 14/12/2026. [Acompanhamento: issue #556](https://github.com/jardimdesoftware/horamais/issues/556).

| Critério | Evidência / situação |
|---|---|
| Dependências | #554, #555 e #557 incorporadas após CI; #553 substituída |
| Branches | 23 locais antigas removidas; remotas concluídas e de PRs resolvidas removidas separadamente; duas versões antigas arquivadas localmente e worktree ativo mantido |
| ACME | #558: estado privado retirado do Git e scanner; conta exposta desativada; HTTPS 200 |
| Cobertura | 133 testes passaram em d1ff311; 84,7% linhas e 39,1% ramificações; meta 90% pendente |
| Wiki | Arquitetura, quatro perfis, execução, testes e privacidade revisados |
| Observabilidade/Portainer | #559: logs, métricas e traces ingeridos na VM; marcador da query ausente; Portainer conectado, seis containers; portas somente no loopback |
| k6 | Duas execuções em stack local descartável; repetição com 2.369 requisições, zero erros, p95 20,38 ms; não mede produção nem anexos |
| Testes atuais | 151 backend e 21 frontend aprovados, além de lint/build e scanners; a porcentagem de cobertura continua sendo a baseline d1ff311 |
| HTTPS | horamais.me acessível; certificado até 16/01/2027, verificado em 13/12 |
| Aceite em produção | #480 aberta para aluno real, upload/download e notificações |
| Governança | Proteção de main/homepage exigem ADMIN; conta disponível tem WRITE |
| Releases | Histórico reconciliado com imagens; frontend 1.0.7 e backend 1.0.14 ausentes; divergências de revisão em 1.0.20/1.0.21 preservadas e explicitadas |
| Publicação | 1.0.24: tag, imagens AMD64/ARM64 e VM em `7174112a`; HTTPS 200 e telemetria conferida |
| Qualidade | #560/#561: análise completa da main `7174112a` aprovada nos três idiomas; API retornou zero achados abertos, atendendo ao critério documentado de Excellent |
| Dependências pendentes | Cinco alertas no lockfile do frontend: quatro moderados e um baixo; quatro são de desenvolvimento. Gates de imagem aprovados para alto/crítico não significam ausência de alertas menores |

Apresentação: **17/12/2026**. A impressão conjunta dos pitch-decks foi sugerida;
depende da organização dos grupos. Nenhuma mensagem de coordenação foi enviada.

O [relatório consolidado](https://github.com/jardimdesoftware/horamais/blob/main/docs/unidade2.md)
liga os procedimentos e os artefatos sanitizados. Cada conclusão exige código,
teste, pipeline e demonstração aplicável. A medição de cobertura e o aceite
ALUNO em produção permanecem abertos; testes sintéticos não encerram #480.

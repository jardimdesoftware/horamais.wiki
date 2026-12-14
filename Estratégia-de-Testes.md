# Estratégia de testes

Revisão: 14/12/2026. Testes em back/tests e front/__tests__.

- Domínio: invariantes e validação das entidades.
- Aplicação: casos de uso com dependências controladas.
- Integração: API em memória, JWT/Identity e PostgreSQL 15 real e descartável
  via Testcontainers; inclui autorização entre cursos e administração.
- Frontend: 21 testes em quatro suítes após #559; não comprovam todas as telas.
- Segurança: Semgrep, CodeQL, ZAP em stack descartável, Trivy e smoke do Garage.

Com .NET 8 e Docker:

```sh
cd back/Back.API
dotnet test Back.sln --configuration Release --collect:'XPlat Code Coverage' --results-directory ../TestResults/unidade2
cd ../../front
npm ci
npm test -- --runInBand
npm run lint
npm run build
```

Execução local em Docker, revisão d1ff311, 13/12/2026: 133 testes do backend
passaram. Coverlet combinado pelo ReportGenerator 5.5.1:

| Medida | Resultado |
|---|---|
| Linhas | 18.910 / 22.309 — 84,7% |
| Ramificações | 475 / 1.214 — 39,1% |
| Métodos | 600 / 1.140 — 52,6% |

Migrations/snapshot estão incluídos. Não houve exclusões para elevar os números.
A meta de 90% continua pendente. Essa medição não inclui o frontend. Priorizar
autorização, aprovação/reprovação, limites de horas, anexos e revogação de acesso.

Após essa baseline, #559 acrescentou privacidade da telemetria e #560 acrescentou
limites de exceções e falhas de e-mail: 151 testes backend (34 domínio, 84 aplicação,
33 integração) aprovados no CI. Esse total não é uma nova porcentagem de cobertura.
O [relatório da baseline](https://github.com/jardimdesoftware/horamais/blob/main/docs/cobertura-backend.md)
explica a concentração em migrations, o escopo do badge e o trabalho restante.

O [ensaio k6](https://github.com/jardimdesoftware/horamais/blob/main/docs/performance-2026-12-13.md)
usou ADMIN sintético, base pequena e consultas locais. A repetição registrou
2.369 requisições, zero erros e p95 20,38 ms. Não mede upload nem capacidade
máxima de produção. Testes do poller cobrem documentação sem imagens,
conteúdo de runtime e revisão-base desconhecida; o deploy cobre rollback.

Para cada requisito, vincular issue → PR → teste → CI → demonstração, com revisão
e data. Teste sintético local não substitui aceite real em produção (#480).

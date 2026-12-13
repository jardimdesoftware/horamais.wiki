# Estratégia de testes

Revisão: 13/12/2026. Testes em back/tests e front/__tests__.

- Domínio: invariantes e validação das entidades.
- Aplicação: casos de uso com dependências controladas.
- Integração: API em memória, JWT/Identity e PostgreSQL 15 real e descartável
  via Testcontainers; inclui autorização entre cursos e administração.
- Frontend: dez testes em três suítes na revisão d1ff311; não comprovam todas as telas.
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

Para cada requisito, vincular issue → PR → teste → CI → demonstração, com revisão
e data. Teste sintético local não substitui aceite real em produção (#480).

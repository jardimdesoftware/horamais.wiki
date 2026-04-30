# Padrao de Desenvolvimento e Gestao de Issues

Este documento estabelece as normas obrigatorias para o fluxo de trabalho, organizacao e rastreabilidade do projeto. O descumprimento destes padroes resultara no fechamento imediato das Issues e rejeicao de Pull Requests.

## 1. Configuracao de Ambiente
Os desenvolvedores devem garantir que o repositorio local contenha os templates oficiais de Issues. Caso nao existam, os arquivos devem ser copiados de:
`https://github.com/ifpebj-ti/horas-discentes/tree/main/.github/ISSUE_TEMPLATE` para a pasta `.github/ISSUE_TEMPLATE` do projeto.

## 2. Protocolo de Abertura de Issues
Toda necessidade de desenvolvimento, correcao ou manutencao deve ser formalizada via Issue antes do inicio de qualquer codificacao.

### 2.1. Selecao de Template
Ao criar uma Issue, e obrigatorio selecionar o modelo adequado:
* **bug_report.md**: Falhas tecnicas e comportamentos inesperados.
* **feature_request.md**: Novas funcionalidades ou capacidades.
* **chore.md**: Manutencao, infraestrutura (Docker, CI/CD) ou configuracoes de ambiente.
* **documentation.md**: Atualizacao de Manuais, Wikis e Readmes.
* **refactor.md**: Melhorias de codigo (SOLID, DDD) sem alteracao de logica de negocio.
* **test.md**: Criacao de suites de testes (unitarios, integrados ou carga).

### 2.2. Campos e Metadados Obrigatorios
Nao sao permitidos campos vazios. Toda Issue deve conter:
* **Titulo**: Deve utilizar prefixos padronizados. Exemplo: `[Feat]: Descricao Curta`.
* **Contexto**: Explicacao da necessidade (o "porque"). Para bugs, incluir obrigatoriamente passos para reproducao.
* **Criterios de Aceite**: Lista de requisitos para que a tarefa seja considerada concluida (Done).
* **Atribuicao**: Todo item deve possuir um Responsavel (Assignee) definido.
* **Metadados do Board**: Devem ser preenchidos os campos:
    * **Priority**: (High, Medium, Low)
    * **Scope**: (Frontend, Backend, Devops, UI/UX, Documentation)
    * **Type**: (Feature, Bug, Task)
    * **Status**: (Backlog, Todo, In Progress, In Review, Impeditive, Done, Legacy)
    * **Labels**: (type bug, good first issue, type chore, type documentation, type feature, type refactor wanted, type improvement, type refactor, type test).

## 3. Padrao de Ramificacao (Branching Strategy)
A rastreabilidade exige que o numero da Issue conste obrigatoriamente no nome da branch.

* **Funcionalidades**: `feat/id-da-issue-breve-descricao` (Ex: `feat/290-enviar-email-secretaria`)
* **Correcoes**: `fix/id-da-issue-breve-descricao` (Ex: `fix/261-bug-calculo-horas`)
* **Manutencao**: `chore/id-da-issue-breve-descricao` (Ex: `chore/312-trivy-migration`)

## 4. Gestao de Pull Requests (PR)
Ao abrir um Pull Request, o desenvolvedor deve obrigatoriamente:
* Vincular o PR a Issue correspondente utilizando as palavras-chave do GitHub.
* Garantir que a branch de origem siga a nomenclatura definida na Secao 3.

## 5. Configuracao e Visualizacao do Board
Para garantir a padronizacao visual e funcional, o Board deve ser configurado com os seguintes campos de visualizacao obrigatorios:

* **Title**: Nome da Issue seguindo o padrao de prefixos.
* **Assignees**: Responsavel tecnico pela execucao da tarefa.
* **Status**: Estado atual do item no fluxo de trabalho.
* **Priority**: Nivel de urgencia da tarefa.
* **Scope**: Area tecnica afetada.
* **Linked pull requests**: Vinculo direto com o codigo em revisao ou mesclado.
* **Labels**: Etiquetas de categorizacao adicional.
* **Type**: Natureza da tarefa.
* **Start date**: Data de inicio da implementacao.
* **End date**: Data de conclusao ou entrega.

### 5.1. Regras de Exibicao
* **Agrupamento**: Obrigatorio o uso de **Group by Status**.

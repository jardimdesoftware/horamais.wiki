# Guia de Testes de Usuário - Sistema Horas Discentes

## Introdução

Este guia tem como objetivo fornecer cenários de teste para validar as funcionalidades do sistema de Horas Discentes do IFPE Campus Belo Jardim. Os testes estão escritos utilizando a metodologia **Gherkin**, que facilita a compreensão dos requisitos através de uma linguagem natural e estruturada.

## Sobre o Método Gherkin

Gherkin é uma linguagem de domínio específico que permite descrever comportamentos de software de forma compreensível tanto para técnicos quanto para não-técnicos. A estrutura básica segue o padrão:

- **Funcionalidade (Feature)**: Descrição de alto nível da funcionalidade
- **Cenário (Scenario)**: Situação específica a ser testada
- **Dado (Given)**: Contexto inicial
- **Quando (When)**: Ação executada
- **Então (Then)**: Resultado esperado
- **E (And)**: Continuação de qualquer uma das cláusulas anteriores

---

## 1. Autenticação e Acesso ao Sistema

### Funcionalidade: Login no Sistema

**Como** um usuário do sistema  
**Eu quero** fazer login com minhas credenciais  
**Para** acessar as funcionalidades do sistema de horas complementares

#### Cenário 1.1: Login bem-sucedido com credenciais válidas ✅

```gherkin
Dado que estou na página de login do sistema
E possuo credenciais válidas (usuário e senha)
Quando eu insiro meu nome de usuário
E insiro minha senha
E clico no botão "Entrar"
Então devo ser redirecionado para a página inicial do sistema
E devo visualizar meu nome no cabeçalho do sistema
```

#### Cenário 1.2: Login com credenciais inválidas ✅

```gherkin
Dado que estou na página de login do sistema
Quando eu insiro um nome de usuário inválido
E insiro uma senha inválida
E clico no botão "Entrar"
Então devo ver uma mensagem de erro "Usuário ou senha incorretos"
E devo permanecer na página de login
E não devo ter acesso ao sistema
```

#### Cenário 1.3: Recuperação de senha ✅

```gherkin
Dado que estou na página de login do sistema
Quando clico no link "Esqueci minha senha"
E insiro meu e-mail cadastrado
E clico em "Enviar"
Então devo receber um e-mail com instruções para redefinir a senha
E devo ver uma mensagem de confirmação "E-mail enviado com sucesso"
```

#### Cenário 1.4: Criação de novo usuário ✅

```gherkin
Dado que estou na página de login do sistema
E que tenho o código de acesso da turma
Quando clico no link "Primeiro Acesso"
Então sou redirecionado para a tela onde coloco o código da turma
Quando clico no botão "Continuar"
Então sou direcionado à tela para cadastro do usuário
Quando preencho todas as informações corretamente
E clico em "Finalizar"
Então o cadastro do meu usuário deve ser realizado
E devo receber uma mensagem com a confirmação do cadastro
```
---

## 2. Cadastro de turmas e atividades (Coordenador/Validador)

### Funcionalidade: Cadastro de novas turmas e atividades

**Como** um coordenador ou validador  
**Eu quero** cadastrar novas turmas e/ou atividades para um curso  
**Para** garantir que atendem aos critérios estabelecidos

#### Cenário 2.1: Cadastro de Turma ✅

```gherkin
Dado que estou autenticado como coordenador ou secretaria
E desejo cadastrar uma nova turma para o curso
Quando vou no menu principal e clico em "Turma"
E na tela de Cadastro de Turma do Curso seleciono "Criar Nova Turma"
E adiciono as informações sobre a turma
E clico em "Criar Turma"
Então a turma deve ser cadastrada
E deve aparecer na lista de turmas do curso
```

#### Cenário 2.2: Edição/Deleção de Turma com informações erradas ✅

```gherkin
Dado que estou autenticado como coordenador, secretaria ou administrador
E desejo remover ou editar uma turma cadastrada de forma errada
Quando vou no menu principal e clico em "Turma"
E na tela de Cadastro de Turma do Curso seleciono a turma com nome errado
E clico em "Visualizar Turma"
Então não devo ter, atualmente, opções de edição ou deleção da turma
```

#### Cenário 2.3: Cadastro de Atividades Complementares ✅

```gherkin
Dado que estou autenticado como coordenador
E estou desejo cadastrar uma atividade complementar para o curso
Quando vou no menu principal clico em "Atividade"
E na tela de Cadastro de Atividade do Curso seleciono "Complementares"
E Clico em "Adicionar Atividade"
E adiciono as informações relacionadas a atividade
E clico em "Salvar Atividade"
Então a atividade deve ser cadastrada
```

#### Cenário 2.4: Cadastro de Atividades de Extensão ✅

```gherkin
Dado que estou autenticado como coordenador
E desejo cadastrar uma atividade de extensão para o curso
Quando vou no menu principal e clico em "Atividade"
E na tela de Cadastro de Atividade do Curso seleciono "Extensão"
E clico em "Adicionar Atividade"
E adiciono as informações relacionadas à atividade
E clico em "Salvar Atividade"
Então a atividade de extensão deve ser cadastrada
```

#### Cenário 2.5: Cadastro de Atividades com informações incorretas/fomato inválido ✅

```gherkin
Dado que estou autenticado como coordenador
E desejo cadastrar uma atividade de extensão ou complementar para o curso
Quando vou no menu principal e clico em "Atividade"
E na tela de Cadastro de Atividade do Curso seleciono "Extensão" ou "Complementar"
E clico em "Adicionar Atividade"
E adiciono as informações relacionadas à atividade de maneira incorreta
| Exemplo de erros: números negativos, maiores que 500, campos obrigatórios vazios |
Então o sistema deve informar o erro no campo específico
E a atividade não deve ser cadastrada
```

#### Cenário 2.6: Edição/Deleção de atividades com informações erradas ✅

```gherkin
Dado que estou autenticado como coordenador/secretaria/Administrador
E desejo remover/alterar uma atividades para o curso cadastrada de forma errada
Quando vou no menu principal clico em "Atividade"
E na tela de Cadastro de Atividades do Curso são apresentadas as atividades
Não tenho informações de edição ou deleção da atividade
```

---

## 3. Cadastro e Submissão de Horas Complementares

### Funcionalidade: Submissão de Atividades Complementares

**Como** um discente  
**Eu quero** cadastrar minhas atividades complementares  
**Para** ter as horas validadas e contabilizadas

#### Cenário 3.1: Cadastro de novo certificado de horas complementares ✅

```gherkin
Dado que estou autenticado como discente
E estou na página de "Principal"
Quando clico no botão "Novo Certificado"
E seleciono o tipo como "Horas Complementares"
E preencho corretamente as informações
E faço upload do certificado em formato PDF
E clico em "Enviar"
Então devo ver uma mensagem "Atividade enviada com sucesso"
E a atividade deve aparecer na lista com status "Pendentes"
```

#### Cenário 3.2: Cadastro de novo certificado de horas de extensão ✅

```gherkin
Dado que estou autenticado como discente
E estou na página de "Principal"
Quando clico no botão "Novo Certificado"
E seleciono o tipo como "Horas de Extensão"
E preencho corretamente as informações
E faço upload do certificado em formato PDF
E clico em "Enviar"
Então devo ver uma mensagem "Atividade enviada com sucesso"
E a atividade deve aparecer na lista com status "Pendentes"
```

#### Cenário 3.3: Tentativa de cadastro sem anexar documento comprobatório ✅

```gherkin
Dado que estou autenticado como discente
E estou no formulário de nova atividade
Quando preencho todos os campos obrigatórios
Mas não faço upload de nenhum documento comprobatório
E clico em "Enviar para validação"
Então devo ver uma mensagem de erro "É obrigatório anexar o documento comprobatório"
E a atividade não deve ser cadastrada
```

#### Cenário 3.4: Cadastro de atividade com arquivo em formato inválido ✅  

```gherkin
Dado que estou autenticado como discente
E estou no formulário de nova atividade
Quando preencho todos os campos obrigatórios
E tento fazer upload de um arquivo em formato ".exe"
Então devo ver uma mensagem de erro "Formato de arquivo não permitido. Use PDF, JPG ou PNG"
E o arquivo não deve ser anexado
```

#### Cenário 3.5: Visualização de atividades cadastradas ✅

```gherkin
Dado que estou autenticado como discente
E possuo atividades cadastradas no sistema
Quando acesso a página "Meus certificados"
Então devo ver uma lista com todos os meus certificados
E para cada atividade devo visualizar:
  | Nome da atividade |
  | Tipo de atividade |
  | Carga horária |
  | Status (Aguardando/Deferida/Indeferida) |
  | Data de submissão | 
E consigo fazer o download o certificado.
```

---

## 4. Validação de Horas Complementares (Coordenador/Validador)

### Funcionalidade: Validação de Certificados 

**Como** um coordenador ou validador  
**Eu quero** analisar e validar as atividades submetidas pelos discentes  
**Para** garantir que atendem aos critérios estabelecidos

#### Cenário 4.1: Visualização de certificados a serem validados ✅

```gherkin
Dado que estou autenticado como coordenador
E estou na página Inicial
E clico em Validar Certificado
Me é apresentada a lista de atividades enviadas a serem validadas
```

#### Cenário 4.2: Aprovação de certificado ✅

```gherkin
Dado que estou autenticado como coordenador
E estou na página Inicial
E clico em Validar Certificado
Me é apresentada a lista de atividades enviadas a serem validadas
Quando clico na atividade para visualizar os detalhes
E verifico o documento comprobatório anexado
E a atividade atende aos critérios estabelecidos
E clico em "Aprovar"
Então a atividade deve ter o status alterado para "Aprovada"
E as horas devem ser contabilizadas no total do discente
```

#### Cenário 4.3: Rejeição de certificado ✅

```gherkin
Dado que estou autenticado como coordenador
E estou na página Inicial
E clico em Validar Certificado
Me é apresentada a lista de atividades enviadas a serem validadas
Quando clico na atividade para visualizar os detalhes
E verifico o documento comprobatório anexado
E a atividade atende aos critérios estabelecidos
E clico em "Rejeitar"
Então a atividade deve ter o status alterado para "Rejeitada"
E as horas não devem ser contabilizadas no total do discente
```

#### Cenário 4.4: Validação parcial de horas

**Regra de negócio implementada**  
A validação parcial de horas é feita com base na tabela `limitehorasaluno`.

Para um determinado tipo de atividade (por exemplo, **Extensão**), existe:

- Um **limite de horas por período**; e  
- Um **limite total de horas**.

Exemplo de regra para Extensão:

- **20 horas por período**  
- **60 horas no total**

Comportamentos:

- Se o discente enviar **60 horas** referentes a **1 período**, o sistema valida **apenas 20 horas**.  
- Se enviar **60 horas** referentes a **2 períodos**, o sistema valida **40 horas** (20 por período).  
- Sempre respeitando também o **limite total** definido em `limitehorasaluno`.

#### Esquema do Cenário: Validação de horas de extensão conforme  'limitehorasaluno'

```gherkin
  Dado que estou autenticado como coordenador
  E existe na tabela limitehorasaluno o limite de 20 horas por período e 60 horas totais para atividades de extensão
  E o discente ainda não possui horas de extensão validadas
  Quando aprovo uma atividade de extensão com carga horária solicitada de <carga_solicitada> horas
  E a atividade foi realizada em <quantidade_periodos> período(s) letivo(s)
  Então o sistema deve calcular automaticamente a carga horária validada
  E a carga horária validada deve ser de <carga_validada> horas
  E essas <carga_validada> horas devem ser registradas como horas validadas de extensão para o discente

```
Exemplos:

    | carga_solicitada | quantidade_periodos | carga_validada | Observação                                                               |
    | 60               | 1                   | 20             | 1 período × 20h/semestre = 20h, mesmo tendo solicitado 60h               |
    | 60               | 2                   | 40             | 2 períodos × 20h/semestre = 40h, respeitando o limite por período        |
    | 30               | 1                   | 20             | Solicitou 30h em 1 período, mas o limite por período é 20h               |
    | 80               | 4                   | 60             | 4 períodos × 20h = 80h, porém o limite total é 60h, então valida só 60h  |

---

## 5. Consulta e Acompanhamento de Horas

### Funcionalidade: Acompanhamento de Horas Complementares

**Como** um discente  
**Eu quero** acompanhar o total de horas validadas  
**Para** saber quantas horas ainda preciso cumprir

#### Cenário 5.1: Visualização do resumo de horas ✅

```gherkin
Dado que estou autenticado como discente
E possuo atividades cadastradas e validadas
Quando acesso a página "Dashboard" ou "Resumo de Horas"
Então devo visualizar:
  | Total de horas obrigatórias | 200 horas |
  | Total de horas cumpridas | 120 horas |
  | Horas pendentes de validação | 40 horas |
  | Horas ainda necessárias | 80 horas |
E devo ver um gráfico ou barra de progresso indicando meu percentual de conclusão
```

#### Cenário 5.2: Filtro de atividades por status ✅

```gherkin
Dado que estou autenticado como discente
E estou na página "Minhas Atividades"
Quando seleciono o filtro "Status" com valor "Deferida"
E clico em "Filtrar"
Então devo ver apenas as atividades com status "Deferida"
E as demais atividades não devem ser exibidas
```

#### Cenário 5.3: Visualização de histórico detalhado ✅

```gherkin
Dado que estou autenticado como discente
Quando clico em uma atividade específica da lista
Então devo ver os detalhes completos:
  | Nome da atividade |
  | Tipo de atividade |
  | Carga horária solicitada |
  | Carga horária validada |
  | Data de submissão |
  | Data de validação |
  | Status |
  | Observações do validador |
  | Documento comprobatório anexado |
```

---

## 6. Relatórios e Exportação

### Funcionalidade: Geração de Relatórios

**Como** um discente ou coordenador  
**Eu quero** gerar relatórios de horas complementares  
**Para** ter um registro formal das atividades

#### Cenário 6.1: Verificar relatório individual (Discente)

```gherkin
Dado que estou autenticado como discente
E estou na página "Minhas Atividades"
Quando clico no botão "Gerar Relatório"
E seleciono o formato "PDF"
E clico em "Exportar"
Então deve ser gerado um arquivo PDF contendo:
  | Dados do discente |
  | Lista de todas as atividades |
  | Total de horas por tipo de atividade |
  | Total geral de horas validadas |
  | Data de geração do relatório |
E o arquivo deve ser baixado automaticamente
```

#### Cenário 6.2: Verificar relatório consolidado (Coordenador)

```gherkin
Dado que estou autenticado como coordenador
E estou na página "Secretaria"
Quando seleciono o filtro "Turma" com valor "2023.1"
E seleciono o período "01/01/2025 a 31/12/2025"
E clico em "Gerar Relatório Consolidado"
Então deve ser gerado um relatório em PDF contendo:
  | Lista de todos os discentes da turma |
  | Total de horas validadas por discente |
  | Status de cumprimento (Completo/Incompleto) |
  | Estatísticas gerais da turma |
```

---

## 7. Notificações e Comunicação

### Funcionalidade: Sistema de Notificações

**Como** um usuário do sistema  
**Eu quero** receber notificações sobre mudanças no status das atividades  
**Para** me manter informado sobre o andamento das validações

#### Cenário 7.1: Notificação de atividade deferida

```gherkin
Dado que sou um discente com uma atividade em análise
Quando o coordenador defere minha atividade
Então devo receber uma notificação no sistema
E devo receber um e-mail com o assunto "Atividade Aprovada"
E a notificação deve conter:
| Nome da atividade |
| Horas validadas |
| Observações do validador |
```

#### Cenário 7.2: Notificação de atividade indeferida

```gherkin
Dado que sou um discente com uma atividade em análise
Quando o coordenador indefere minha atividade
Então devo receber uma notificação no sistema
E devo receber um e-mail com o assunto "Atividade Não Aprovada"
E a notificação deve conter:
  | Nome da atividade |
  | Motivo da rejeição |
  | Orientações para reenvio (se aplicável) |
```

---

## 8. Gestão de Usuários (Administrador)

### Funcionalidade: Gerenciamento de Usuários e Cursos

**Como** um administrador do sistema  
**Eu quero** gerenciar os usuários e suas permissões bem como cursos
**Para** garantir o controle de acesso adequado


#### Cenário 8.1: Cadastro de novo curso ✅

```gherkin
Dado que estou autenticado como administrador
E estou na página inicial
Quando clico em "Novo curso"
E preencho as informações sobre o curso
E clico em "Criar Curso"
O curso deve ser criado 
E deve aparecer na lista de cursos.
```

#### Cenário 8.2: Alteração/remoção de curso ✅

```gherkin
Dado que estou autenticado como administrador
E estou na página inicial
Quando clico em "Gerenciar curso"
Desejo alterar ou remover o curso.
```

#### Cenário 8.3: Cadastro de coordenador em um curso ✅

```gherkin
Dado que estou autenticado como administrador
E estou na página inicial
Quando clico em "Gerenciar curso" de um determinado curso
E clico em Adicionar Coordenador
E digito o e-mail institucional do coordenador
E clico em Enviar convite
O coordenador recebe o e-mail com instruções para criação de conta.
```

#### Cenário 8.4: Alteração de coordenador em um curso ✅

```gherkin
Dado que estou autenticado como administrador
E estou na página inicial
Quando clico em "Gerenciar curso" de um determinado curso
Desejo alterar ou remover o coordenador.
```

#### Cenário 8.5: Alteração de senha perfil de usuário administrador ✅

```gherkin
Dado que estou autenticado como administrador
Desejo alterar a senha do usuário administrador.
```
---


## 9. Recursos de Busca e Filtros

### Funcionalidade: Busca e Filtros Avançados

**Como** um coordenador/secretaria
**Eu quero** buscar e filtrar atividades  
**Para** facilitar o processo de validação

#### Cenário 9.1: Busca por nome do discente ✅

```gherkin
Dado que estou autenticado como coordenador/secreatária
E estou na página "Gerenciamento de Horas dos Alunos"
Quando digito "Aluno 1" no campo de busca 
Nenhum aluno é apresentado
```
---

## 10. Segurança e Controle de Acesso

### Funcionalidade: Controle de Acesso por Perfil

**Como** sistema  
**Eu quero** garantir que usuários só acessem funcionalidades permitidas para seu perfil  
**Para** manter a segurança e integridade dos dados

#### Cenário 10.1: Tentativa de acesso não autorizado ✅

```gherkin
Dado que estou autenticado como outro usuário que não administrador
Quando tento acessar diretamente a URL "/curso
Então devo receber uma mensagem de erro "Acesso não autorizado"
E devo ser redirecionado para minha página inicial
E o acesso não deve ser permitido
```

#### Cenário 10.2: Logout e expiração de sessão ✅

```gherkin
Dado que estou autenticado no sistema
Quando clico no botão "Sair"
Então devo ser desconectado do sistema
E devo ser redirecionado para a página de login
E não devo conseguir acessar páginas internas sem fazer login novamente
```

---

## Considerações Finais

Este guia de testes cobre os principais fluxos do sistema de Horas Discentes. Recomenda-se:

1. **Executar os testes na ordem apresentada** para garantir que funcionalidades básicas estejam operacionais antes de testar funcionalidades avançadas
2. **Documentar todos os bugs encontrados** com capturas de tela e passos para reprodução
3. **Realizar testes em diferentes navegadores** (Chrome, Firefox, Edge, Safari)
4. **Testar em dispositivos móveis** para verificar a responsividade
5. **Validar as regras de negócio** específicas da instituição

### Perfis de Teste Sugeridos

- **Discente**: Usuário comum que submete atividades
- **Coordenador**: Valida atividades e gera relatórios
- **Administrador**: Gerencia usuários e configurações do sistema

#### Critérios de Aceitação Gerais

Os cenários descritos neste documento devem seguir, sempre que possível, os seguintes critérios gerais:

1. Todos os formulários devem validar campos obrigatórios
2. Mensagens de erro devem ser claras, específicas e orientativas
3. A interface deve ser responsiva em diferentes dispositivos (desktop, tablet, mobile)
4. Documentos em PDF devem ser aceitos, armazenados e gerados corretamente
5. Apenas formatos de arquivo permitidos (PDF, JPG, PNG) devem ser aceitos para upload
6. E-mails (quando configurados) devem ser enviados com as informações corretas
7. Perfis de acesso devem respeitar as permissões definidas (discente, coordenador, secretaria/administrador)
8. Logs de erros críticos devem ser registrados para análise posterior

---

**Versão do Documento**: 1.2 
**Data de Criação**: 15/11/2025 
**Responsável**: Equipe do Projeto Horas Discentes – IFPE Campus Belo Jardim
*Baseado em**: Manual do Usuário e User Stories do sistema Horas Discentes/HoraMais
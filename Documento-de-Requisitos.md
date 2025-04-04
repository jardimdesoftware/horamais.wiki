# 📄 Documento de Requisitos – Horas Discentes

## 1. Introdução 

### 1.1 Objetivos

Este documento tem como objetivo apresentar os requisitos funcionais e não funcionais do sistema Horas Discentes. Através dele, os membros da equipe de desenvolvimento poderão compreender as funcionalidades esperadas pela aplicação e implementá-las de forma organizada, enquanto a coordenação do curso terá clareza sobre o escopo e a capacidade do sistema.

### 1.2 Escopo 

O sistema Horas Discentes visa desenvolver uma plataforma simples e responsiva para gerenciar o envio, validação e acompanhamento das horas complementares exigidas aos estudantes do curso de Engenharia de Software do IFPE - Campus Belo Jardim. O foco principal é permitir o upload de certificados, o cálculo automático de horas por categoria e a visualização do progresso por parte dos estudantes, sem integração com sistemas externos neste primeiro momento.

### 2. Descrição Geral 

O sistema contempla dois perfis de usuários, com permissões distintas:

* Estudante:
Pode se cadastrar, fazer login, enviar certificados em PDF, acompanhar o status da validação e consultar o total de horas acumuladas por categoria.

* Coordenador/Admin:
Pode visualizar todos os certificados enviados, aprovar ou reprovar manualmente, adicionar comentários nos documentos enviados e ter acesso ao painel geral da turma.

### 2.2 Requisitos Funcionais

| **Requisito**                                 | **Ordem** | **História de Usuário**                                                                                         | **Prioridade** | **Critério de Aceitação**                                                                                   |
|-----------------------------------------------|-----------|------------------------------------------------------------------------------------------------------------------|----------------|-------------------------------------------------------------------------------------------------------------|
| Cadastro de aluno                             | 1         | Como aluno, quero me cadastrar no sistema para registrar minhas horas complementares.                         | Essencial      | Cadastro com nome, matrícula, curso e senha com sucesso.                                                     |
| Login no sistema                              | 2         | Como usuário (aluno, secretaria, coordenador ou secretaria do campus), quero fazer login para acessar funções. | Essencial      | Login validado com credenciais corretas. Permissões por perfil.                                              |
| Enviar certificado                            | 3         | Como aluno, quero enviar certificados com descrição e carga horária.                                          | Essencial      | Upload de PDF com categoria, data, instituição, carga horária.                                               |
| Visualizar certificados enviados              | 4         | Como aluno, quero ver meus certificados e status de validação.                                                | Essencial      | Lista com status: pendente, aprovado, reprovado.                                                             |
| Validar certificados (Secretaria do Curso)    | 5         | Como secretaria do curso, quero aprovar ou reprovar certificados dos estudantes.                              | Essencial      | Tela de gestão com filtros, comentários e registro da ação.                                                  |
| Assinar carga horária final (Coordenador)     | 6         | Como coordenador, quero assinar digitalmente a carga horária validada dos estudantes.                         | Importante     | Visão por aluno, botão de assinatura, histórico de aprovação.                                                |
| Gerenciar categorias de atividade             | 7         | Como secretaria do curso, quero cadastrar e editar categorias válidas de atividades.                          | Importante     | Ex: Palestras, Cursos, Monitorias, Estágios.                                                                 |
| Cadastrar cursos e turmas                     | 8         | Como secretaria do curso, quero manter os dados de cursos e turmas atualizados.                               | Importante     | Criação, edição e exclusão de cursos e turmas.                                                               |
| Configurar regras de horas por categoria      | 9         | Como secretaria do curso, quero definir limites de carga horária por categoria.                               | Desejável      | Ex: máximo de 40h para cursos, mínimo de 10h para monitoria.                                                 |
| Visualizar relatório de progresso (todos)     | 10        | Como secretaria, coordenador ou secretaria do campus, quero ver o progresso dos estudantes.                   | Importante     | Painel com gráfico ou tabela por categoria e status.                                                         |
| Visualizar alunos validados (Secretaria Campus)| 11        | Como secretaria do campus, quero ver alunos com carga horária final assinada para fins de documentação.       | Importante     | Relatório de alunos por curso e ano com status “assinado”.                                                   |
| Exportar relatório final                      | 12        | Como secretaria do campus, quero exportar os dados finais dos alunos em formato institucional.                | Desejável      | Exportação em PDF ou CSV com nome, matrícula, horas totais e assinatura.                                     |
| Gerenciar acesso por curso (Secretaria Campus)| 13        | Como secretaria do campus, quero ativar ou desativar cursos no sistema.                                       | Desejável      | Permite vincular ou remover acesso da Secretaria do Curso.                                                   |

### 2.3 Requisitos Não Funcionais 

#### 2.3.1 Segurança 

* O sistema deve proteger dados pessoais e acadêmicos de todos os usuários através de criptografia de senhas e uso de tokens de autenticação.

* As ações críticas (validação, reprovação, assinatura, etc.) devem ser registradas em logs auditáveis.

* Apenas usuários autenticados com perfis válidos (aluno, secretaria, coordenador, secretaria do campus) terão acesso às funcionalidades do sistema.

#### 2.3.2 Desempenho

* O sistema deve responder às interações do usuário em menos de 2 segundos na média.

* Deve suportar, no mínimo, 100 usuários simultâneos em horários de pico sem degradação perceptível de desempenho.

#### 2.3.3 Usabilidade

* A interface deve ser intuitiva e simples de usar, mesmo para usuários com pouca familiaridade com tecnologia.

* O tempo estimado de aprendizado para navegação e uso das principais funcionalidades deve ser inferior a 30 minutos.

* O sistema deve utilizar componentes visuais claros e acessíveis (ex: botões de ação bem identificados, feedback de sucesso ou erro).

#### 2.3.4 Escalabilidade 

* O sistema será desenvolvido exclusivamente para atender ao curso de Engenharia de Software do IFPE - Campus Belo Jardim.

* O banco de dados, regras de negócio e estrutura organizacional serão limitados ao contexto desse curso.

#### 2.3.5 Compatibilidade 

* O sistema deve ser acessível via navegador web, compatível com os principais navegadores atualizados: Google Chrome, Mozilla Firefox, Microsoft Edge e Safari.

* Não é necessária instalação de plugins ou aplicativos externos.

#### 2.3.6 Responsividade

A interface deve se adaptar automaticamente a diferentes tamanhos de tela, funcionando corretamente em:

* Computadores desktop;

* Notebooks;

* Tablets;

* Smartphones.

#### 2.3.8 Disponibilidade 

* O sistema deve estar acessível 24h por dia, com foco em alta disponibilidade durante períodos críticos, como semanas de encerramento de semestre.

* Em caso de manutenção, uma mensagem de aviso deverá ser exibida para os usuários.

#### 2.3.9 Manutenibilidade 

* O sistema deve ser desenvolvido com código limpo e modular, facilitando futuras manutenções por novas equipes acadêmicas.

## 3. Conclusão

Este documento garante que todas as funcionalidades do sistema Horas Discentes estejam alinhadas aos fluxos acadêmicos e institucionais do IFPE. Com a distinção clara de responsabilidades entre Secretaria do Curso, Secretaria do Campus e Coordenador, a ferramenta poderá atender de forma robusta e organizada às demandas de controle e validação das atividades complementares.




















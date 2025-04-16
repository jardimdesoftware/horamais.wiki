# 📄 Documento de Modelagem de Dados

## 1. Introdução 

Este documento tem como objetivo descrever a modelagem de dados do sistema Horas Discentes, que gerencia atividades complementares realizadas por alunos durante sua graduação. A modelagem foi realizada com base nos requisitos levantados e segue o modelo Entidade-Relacionamento, com mapeamento para banco relacional (PostgreSQL).


## 2. Visão Geral do Modelo

O sistema é composto por usuários de diferentes papéis (aluno, coordenador, secretário, administrador), atividades complementares, categorias de atividades e registros de submissões com status de aprovação. Cada entidade foi modelada com atributos adequados, e as relações refletem as interações entre usuários, cursos, e submissões.

## 3. Entidades e Atributos

### 3.1 Usuário (`Usuario`)

| Campo       | Tipo         | Restrições                                                    |
|-------------|--------------|---------------------------------------------------------------|
| id          | UUID         | PK, NOT NULL                                                  |
| nome        | VARCHAR(100) | NOT NULL                                                      |
| email       | VARCHAR(100) | UNIQUE, NOT NULL                                              |
| senha_hash  | TEXT         | NOT NULL                                                      |
| role        | ENUM         | (‘aluno’, ‘coordenador’, ‘secretario’, ‘admin’)               |
| campus_id   | UUID         | FK → `Campus(id)`                                             |
| curso_id    | UUID         | FK → `Curso(id)` (opcional para não-alunos)                  |

---

### 3.2 Curso (`Curso`)

| Campo                 | Tipo         | Restrições              |
|----------------------|--------------|-------------------------|
| id                   | UUID         | PK, NOT NULL            |
| nome                 | VARCHAR(100) | NOT NULL                |
| campus_id            | UUID         | FK → `Campus(id)`       |
| carga_horaria_minima | INT          | NOT NULL                |

---

### 3.3 Campus (`Campus`)

| Campo | Tipo         | Restrições   |
|-------|--------------|--------------|
| id    | UUID         | PK, NOT NULL |
| nome  | VARCHAR(100) | NOT NULL     |

---

### 3.4 Atividade Complementar (`AtividadeComplementar`)

| Campo            | Tipo         | Restrições                                                      |
|------------------|--------------|-----------------------------------------------------------------|
| id               | UUID         | PK, NOT NULL                                                    |
| titulo           | VARCHAR(150) | NOT NULL                                                        |
| descricao        | TEXT         | NOT NULL                                                        |
| categoria_id     | UUID         | FK → `CategoriaAtividade(id)`                                   |
| aluno_id         | UUID         | FK → `Usuario(id)`                                              |
| data_realizacao  | DATE         | NOT NULL                                                        |
| carga_horaria    | INT          | NOT NULL                                                        |
| status           | ENUM         | (‘pendente’, ‘aprovada’, ‘rejeitada’)                           |
| observacao       | TEXT         | NULL                                                            |
| data_submissao   | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP                                       |
| data_aprovacao   | TIMESTAMP    | NULL                                                            |
| avaliador_id     | UUID         | FK → `Usuario(id)` (quem aprovou/rejeitou)                      |

---

### 3.5 Categoria de Atividade (`CategoriaAtividade`)

| Campo     | Tipo         | Restrições   |
|-----------|--------------|--------------|
| id        | UUID         | PK, NOT NULL |
| nome      | VARCHAR(100) | NOT NULL     |
| descricao | TEXT         | NULL         |

---

## 4. Relacionamentos

- Um **Campus** possui **vários Cursos**.
- Um **Curso** pertence a **um Campus**.
- Um **Curso** possui **vários Alunos** (usuários com role ‘aluno’).
- Um **Aluno** realiza **várias Atividades Complementares**.
- Uma **Atividade** pertence a uma **Categoria**.
- Uma **Atividade** é aprovada ou rejeitada por um **Usuário avaliador** (coordenador ou secretário).

---

## 5. Diagrama ER (descrito em texto)

[Campus] ---< [Curso] ---< [Usuario] >--- [AtividadeComplementar] --- [CategoriaAtividade] | +--- Avaliada por ---> [Usuario (Avaliador)]

yaml
Copiar código

---

## 6. Restrições de Integridade

- **Integridade de Domínio:**  
  - `status` da atividade limitado a valores permitidos.  
  - `role` do usuário limitado a tipos válidos.

- **Integridade Referencial:**  
  - Exclusão de curso/campus apenas se não houver dependências.  
  - A submissão de atividade exige vínculo com aluno e categoria.

- **Integridade de Entidade:**  
  - `email` do usuário deve ser único.  
  - `id` das entidades com UUID como identificador único.

---

## 7. Considerações Finais

A modelagem de dados foi construída visando flexibilidade para diferentes perfis de usuários e escalabilidade para diferentes campi e cursos. A utilização de UUIDs permite distribuição eficiente entre ambientes. A modelagem garante segurança e integridade com uso de restrições claras e relacionamentos bem definidos.











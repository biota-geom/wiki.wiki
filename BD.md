| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [Configuração](configuração) | [**Arquitetura**](arquitetura) | [**Banco de dados**](bd) | [Frontend](frontend) | [Backend](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |

**Sumário**
- [Introdução](#introdução)
- [Visão Geral do Banco de Dados](#visão-geral-do-banco-de-dados)
- [Modelo Conceitual](#modelo-conceitual)
- [Dicionário de Dados](#dicionário-de-dados)
- [Modelo Lógico Relacional](#modelo-lógico-relacional)
- [Conclusão](#conclusão)

---

# Introdução

O BiotaGeom é um sistema voltado à gestão de licenciamento ambiental e indicadores ESG de empresas. A plataforma permite acompanhar licenças, condicionantes, obrigações e alertas, além de registrar legislações aplicáveis e métricas ESG associadas a padrões GRI. O objetivo do banco de dados é armazenar de forma organizada esses processos, garantindo rastreabilidade dos prazos, das obrigações e do desempenho ambiental de cada cliente.

# Visão Geral do Banco de Dados

O banco de dados do BiotaGeom é relacional e utiliza o SGBD **[PostgreSQL](https://www.postgresql.org)**. A escolha se justifica pela robustez, pelo suporte a tipos de dados avançados e por ser uma solução open source consolidada no mercado, facilitando manutenção e escalabilidade.

As principais entidades do sistema compreendem:

  * **users**: Usuários administrativos do sistema.
  * **customers**: Clientes atendidos pela plataforma (empresas licenciadas).
  * **customer_address**: Endereços vinculados a um cliente.
  * **sectors**: Setores de atuação dos clientes.
  * **issuing_agency**: Órgãos emissores de licenças e legislações (ex: FEPAM, IBAMA).
  * **legislation**: Legislações ambientais aplicáveis.
  * **license**: Licenças ambientais emitidas para um cliente.
  * **license_type**: Tipos de licença (ex: LP, LI, LO).
  * **license_condition**: Condicionantes vinculadas a uma licença.
  * **obligation**: Obrigações a serem cumpridas por um cliente.
  * **obligation_category**: Categorias das obrigações.
  * **alert**: Alertas gerados a partir de licenças, condicionantes, obrigações ou clientes.
  * **environmental_topics**: Temas ambientais de interesse de um cliente.
  * **gri_standard**: Padrões GRI de relato ESG.
  * **esg_metric**: Métricas ESG vinculadas a um padrão GRI.
  * **esg_measurement**: Medições periódicas de uma métrica ESG.

# Modelo Conceitual

<p align="center">
<img width="700px" alt="BiotaGeomDiagramaConceitual" src="https://github.com/user-attachments/assets/785cba7b-ed6b-41fc-8734-7ef840575f39" />
</p>

# Dicionário de Dados

## users

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do usuário | PK |
| email | String | Email de acesso | UNIQUE, NOT NULL |
| password_hash | String | Senha criptografada | NOT NULL |
| is_active | Boolean | Indica se o usuário está ativo | NOT NULL |
| is_admin | Boolean | Indica se o usuário é administrador | NOT NULL |
| last_login_at | DateTime | Último acesso | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

## customers

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do cliente | PK |
| name | String | Razão social / nome | NOT NULL |
| document | String | CNPJ/CPF | UNIQUE, NOT NULL |
| document_type | String | Tipo de documento | NOT NULL |
| email | String | Email de contato | — |
| owner_name | String | Nome do responsável | — |
| owner_email | String | Email do responsável | — |
| owner_phone | String | Telefone do responsável | — |
| sector_id | UUID | Setor associado | FK |
| is_active | Boolean | Indica se o cliente está ativo | NOT NULL |
| is_deleted | Boolean | Exclusão lógica | NOT NULL |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **customers N:1 sectors** — cada cliente pertence a um setor.
- **customers 1:N customer_address** — um cliente pode ter vários endereços.
- **customers 1:N license, obligation, alert** — um cliente possui várias licenças, obrigações e alertas.
- **customers N:N environmental_topics** (via customer_environmental_topics) — um cliente pode se relacionar com vários temas ambientais.

## customer_address

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do endereço | PK |
| customer_id | UUID | Cliente associado | FK |
| type | String | Tipo de endereço | — |
| street | String | Logradouro | NOT NULL |
| number | String | Número | — |
| city | String | Cidade | NOT NULL |
| state | String | Estado | NOT NULL |
| postal_code | String | CEP | — |
| country_code | String | Código do país | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **customer_address N:1 customers** — cada endereço pertence a um cliente.

## sectors

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do setor | PK |
| name | String | Nome do setor | NOT NULL |
| description | String | Descrição | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **sectors 1:N customers** — um setor agrupa vários clientes.

## issuing_agency

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do órgão | PK |
| name | String | Nome do órgão | NOT NULL |
| acronym | String | Sigla | — |
| sphere | String | Esfera (federal, estadual, municipal) | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **issuing_agency 1:N legislation** — um órgão publica várias legislações.
- **issuing_agency 1:N license** — um órgão emite várias licenças.

## legislation

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador da legislação | PK |
| agency_id | UUID | Órgão emissor | FK |
| title | String | Título | NOT NULL |
| number | String | Número da norma | — |
| sphere | String | Esfera | — |
| publication_date | DateTime | Data de publicação | — |
| summary | String | Resumo | — |
| source_url | String | Link da fonte | — |
| is_new | Boolean | Indica se é uma norma recente | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **legislation N:1 issuing_agency** — cada legislação pertence a um órgão emissor.
- **legislation 1:N alert** — uma legislação pode gerar vários alertas.

## license_type

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador do tipo | PK |
| code | String | Código (ex: LP, LI, LO) | NOT NULL |
| name | String | Nome do tipo de licença | NOT NULL |
| description | String | Descrição | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **license_type 1:N license** — um tipo de licença classifica várias licenças.

## license

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador da licença | PK |
| customer_id | UUID | Cliente associado | FK |
| agency_id | UUID | Órgão emissor | FK |
| license_type_id | UUID | Tipo de licença | FK |
| process_number | String | Número do processo | NOT NULL |
| issue_date | DateTime | Data de emissão | — |
| expiration_date | DateTime | Data de validade | — |
| status | String | Situação da licença | NOT NULL |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **license N:1 customers, issuing_agency, license_type**
- **license 1:N license_condition** — uma licença possui várias condicionantes.
- **license 1:N obligation** — uma licença pode gerar várias obrigações.
- **license 1:N alert** — uma licença pode gerar vários alertas.

## license_condition

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| license_id | UUID | Licença associada | FK |
| item_number | String | Número do item na licença | NOT NULL  |
| responsible_name | String | Responsável pelo cumprimento | — |
| description | String | Descrição da condicionante | — |
| condition_type | String | Tipo da condicionante | — |
| periodicity | String | Periodicidade | — |
| deadline | DateTime | Prazo | — |
| due_date | DateTime | Data de vencimento | — |
| alert_date | DateTime | Data de disparo do alerta | — |
| status | String | Situação | NOT NULL |
| completion_date | DateTime | Data de conclusão | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **license_condition N:1 license** — cada condicionante pertence a uma licença.
- **license_condition 1:N alert** — uma condicionante pode gerar vários alertas.

## obligation_category

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| name | String | Nome da categoria | NOT NULL |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **obligation_category 1:N obligation** — uma categoria agrupa várias obrigações.

## obligation

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| customer_id | UUID | Cliente associado | FK |
| license_id | UUID | Licença associada | FK |
| category_id | UUID | Categoria | FK |
| title | String | Título | NOT NULL |
| description | String | Descrição | — |
| due_date | DateTime | Data de vencimento | — |
| status | String | Situação | NOT NULL |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **obligation N:1 customers, license, obligation_category**
- **obligation 1:N alert** — uma obrigação pode gerar vários alertas.

## alert

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| customer_id | UUID | Cliente associado | FK |
| license_id | UUID | Licença associada | FK |
| license_condition_id | UUID | Condicionante associada | FK |
| obligation_id | UUID | Obrigação associada | FK |
| legislation_id | UUID | Legislação associada | FK |
| type | String | Tipo do alerta | NOT NULL |
| severity | String | Gravidade | — |
| title | String | Título | NOT NULL |
| message | String | Mensagem | — |
| due_date | DateTime | Data de vencimento | — |
| status | String | Situação | NOT NULL |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **alert N:1 customers, license, license_condition, obligation, legislation** — um alerta pode se originar de diferentes entidades do sistema, conforme o tipo.

### Regras de Negócio
- Um alerta deve estar vinculado a pelo menos uma entidade de origem (licença, condicionante, obrigação, legislação ou cliente).

## environmental_topics

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| name | String | Nome do tema ambiental | NOT NULL |
| description | String | Descrição | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **environmental_topics N:N customers** (via customer_environmental_topics).

## customer_environmental_topics

Tabela associativa entre `customers` e `environmental_topics`.

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| customer_id | UUID | Cliente | FK |
| environmental_topic_id | UUID | Tema ambiental | FK |

### Relacionamentos
- **customer_environmental_topics N:1 customers**
- **customer_environmental_topics N:1 environmental_topics**

## gri_standard

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| code | String | Código do padrão GRI | NOT NULL |
| name | String | Nome | NOT NULL |
| pillar | String | Pilar ESG (ambiental, social, governança) | — |
| description | String | Descrição | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **gri_standard 1:N esg_metric** — um padrão GRI orienta várias métricas.

## esg_metric

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| gri_standard_id | UUID | Padrão GRI relacionado | FK |
| name | String | Nome da métrica | NOT NULL |
| unit | String | Unidade de medida | — |
| pillar | String | Pilar ESG | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **esg_metric N:1 gri_standard** (opcional) — uma métrica pode estar vinculada a um padrão GRI.
- **esg_metric 1:N esg_measurement** — uma métrica possui várias medições ao longo do tempo.

## esg_measurement

| Campo | Tipo | Descrição | Restrição |
|---|---|---|---|
| id | UUID | Identificador | PK |
| metric_id | UUID | Métrica associada | FK |
| reference_month | String | Mês de referência | NOT NULL |
| value | Decimal | Valor medido | NOT NULL |
| source | String | Fonte da medição | — |
| created_at | DateTime | Data de criação | NOT NULL |
| updated_at | DateTime | Data de atualização | NOT NULL |

### Relacionamentos
- **esg_measurement N:1 esg_metric** — cada medição pertence a uma métrica.

# Modelo Lógico Relacional

<p align="center">
<img width="700px" alt="BiotaGeomDiagramaLogico" src="https://github.com/user-attachments/assets/06c1d41b-88e5-414f-a23d-85b5f0461e27" />
</p>

# Conclusão

O modelo de dados do BiotaGeom foi estruturado para conectar o ciclo de licenciamento ambiental (legislação, órgãos, licenças e condicionantes) ao acompanhamento de obrigações e alertas por cliente, além de permitir o registro de indicadores ESG alinhados a padrões GRI. Com o PostgreSQL como SGBD, o sistema busca aliar consistência dos dados e flexibilidade para o crescimento da base de clientes e indicadores acompanhados.
| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [Configuração](configuração) | [**Arquitetura**](arquitetura) | [Banco de dados](bd) | [Frontend](frontend) | [Backend](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |

Diagrama de deploy

<img width="1279" height="892" alt="image" src="https://github.com/user-attachments/assets/6dd32df6-9b05-490f-9281-bbb849e71df5" />


# 🏗️ Arquitetura

## Visão Macro

A plataforma *BiotaGeom* segue uma arquitetura *web desacoplada*: frontend e backend vivem em repositórios separados e se comunicam exclusivamente via API REST (HTTP + JSON, autenticação por Bearer token).

mermaid
flowchart LR
    subgraph FE["Frontend — frontend-biota-geom"]
        direction TB
        UI[React 19 SPA]
        ROUTER[React Router DOM]
        GUARDS["Guards: PublicOnlyRoute / ProtectedRoute"]
        STATE["Zustand — useAuth"]
        HTTP["http.ts (fetch wrapper)"]
        UIKIT["Tailwind CSS 4 + shadcn/ui"]
    end

    subgraph BE["Backend — backend-biota-geom"]
        direction TB
        CTRL["Controllers (presentation)"]
        JWTG[JwtAuthGuard]
        UC["Use Cases (application)"]
        DOM["Entities (domain)"]
        REPO["Repositories (infra / Prisma)"]
        AUTH["Auth: JWT + Argon2"]
    end

    DB[("PostgreSQL + PostGIS")]

    UI --> ROUTER --> GUARDS --> STATE
    UI --> UIKIT
    STATE --> HTTP
    HTTP -- "REST · Authorization: Bearer token" --> CTRL
    CTRL --> JWTG --> UC
    UC --> DOM
    UC --> REPO
    AUTH -.-> JWTG
    AUTH -.-> UC
    REPO --> DB


## Repositórios

| Repositório              | Descrição                                       |
| ------------------------- | -------------------------------------------------- |
| frontend-biota-geom     | Interface web da plataforma (React + Vite)          |
| backend-biota-geom      | API REST e regras de negócio (NestJS + Prisma)      |
| frontend-biota-geom/wiki| Documentação do projeto (este documento)            |

## Backend

Stack: *Node.js, **TypeScript, **NestJS, **PostgreSQL/PostGIS, **Prisma, **Docker Compose, **Swagger*.

### Estilo Arquitetural

O backend segue uma arquitetura em camadas por módulo (Clean/Hexagonal), organizada dentro de src/modules/<módulo>:

| Camada         | Pasta           | Responsabilidade                                                           |
| -------------- | ---------------- | ---------------------------------------------------------------------------- |
| presentation | presentation/  | Controllers REST, DTOs de entrada/saída, filtros de exceção, guards          |
| application  | application/   | Use cases: orquestração das regras de negócio                                |
| domain       | domain/        | Entidades, interfaces de repositório (portas) e erros de domínio             |
| infra        | infra/         | Implementações concretas (Prisma repositories, serviços externos, mappers)   |
| config       | src/config/    | Validação de variáveis de ambiente                                           |
| common       | src/common/    | Throttling e validação compartilhadas entre módulos                          |
| prisma       | src/prisma/    | Módulo/serviço de acesso ao Prisma Client                                    |

Cada módulo (auth, customers, esg-metrics, sectors, users) declara suas próprias camadas e injeta as implementações de infra nas interfaces definidas em domain (padrão porta/adaptador), por exemplo:

ts
providers: [
  { provide: CustomerRepository, useClass: PrismaCustomerRepository },
  ListCustomersUseCase,
  RemoveCustomerUseCase,
]


### Módulos e Endpoints

| Módulo        | Rota base          | Endpoints                                                    |
| ------------- | -------------------- | --------------------------------------------------------------- |
| auth        | /auth             | POST /register, POST /login, POST /refresh, GET /me    |
| customers   | /customers        | GET /, DELETE /:id (soft delete)                            |
| esg-metrics | /api/esg-metrics  | GET /, POST /                                               |
| sectors     | —                   | Entidade de domínio consumida por customers                   |
| users       | —                   | Domínio de usuário, usado pelo módulo auth                    |

### Banco de Dados

Modelagem via Prisma (prisma/schema.prisma), com PostGIS habilitado para dados geoespaciais:

- users: contas de acesso (admin/cliente), com hash de senha via Argon2.
- customers: clientes da plataforma, com soft delete (isDeleted) e vínculo opcional a sectors e customer_address.
- sectors: setores de atuação dos clientes.
- esg_metric: métricas ESG (pilares Ambiental/Social/Governança), globais ou por cliente.

### Qualidade e CI (backend)

- Lint (ESLint) + formatação (Prettier) + typecheck (TypeScript) + testes unitários (Jest) rodam no CI (quality.yml) a cada PR e push em main.
- Cobertura mínima de 85% (statements/functions/lines/branches) nos arquivos .ts alterados, com folga de 70% em branches para arquivos decorados (@Injectable(), @Controller(), etc.).
- docker-build.yml valida o build multi-stage da imagem Docker a cada PR.

## Frontend

Stack: *React 19 + TypeScript* (modo estrito), *Vite, **Tailwind CSS 4* (CSS-first) + *shadcn/ui* (Radix UI), *React Router DOM 7, **Zustand* (hoje, apenas autenticação), *Vitest + Testing Library + jsdom, **StrykerJS* (mutação), *ESLint/Prettier/Husky/lint-staged/Commitlint*.

### Estilo Arquitetural

O frontend segue uma organização por camadas dentro de src/:

| Camada                       | Responsabilidade                                                          |
| ----------------------------- | ----------------------------------------------------------------------------- |
| app                        | Setup global, providers e configuração de rotas (app/router)             |
| pages                      | Composição das telas associadas a cada rota                                |
| components                 | Componentes compartilhados (ui, ui/shadcn, layout, feedback)        |
| features                   | Regras de domínio, hooks e tipos por contexto (auth, companies, …)     |
| services/api               | Comunicação real com o backend (fetch wrapper + módulos por domínio)       |
| styles                     | Entrada única do Tailwind e tokens de tema                                  |
| hooks / utils / types  | Código compartilhado apenas quando há reuso real                            |
| tests                      | Testes espelhando pages/, components/, routes/, services/, state/ |

Componentes nunca chamam fetch diretamente — toda chamada real passa por src/services/api. Domínios ainda não integrados (empresas, licenças, indicadores etc.) usam dados mockados (*.mock.ts / MOCK_*) até a integração real ser feita.

### Rotas e Guards de Autenticação

As rotas ficam centralizadas em src/app/router/routes.ts e são protegidas por dois guards baseados no status do Zustand (useAuth):

| Guard             | Regra                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------- |
| PublicOnlyRoute  | /login e /register. Usuário autenticado é redirecionado para longe dessas telas.         |
| ProtectedRoute   | /admin/* e /companies/*. Usuário não autenticado é redirecionado para /login, preservando o destino em location.state.from. |

Rotas preparadas na aplicação:

- /login, /register
- /admin/companies, /admin/legislation, /admin/indicators
- /companies/:companyId/dashboard
- /companies/:companyId/licenses e /companies/:companyId/licenses/:licenseId
- /companies/:companyId/obligations
- /companies/:companyId/legislation
- /companies/:companyId/indicators
- /companies/:companyId/documents

Fluxos de criação são modais abertos nas páginas de contexto (ex.: CreateCompanyModal) — não há rotas /new.

mermaid
flowchart TD
    START([Acesso a uma rota]) --> STATUS{Status de auth}
    STATUS -->|idle/loading| LOADER[FullPageLoader]
    STATUS -->|unauthenticated + rota protegida| LOGIN[Redireciona para /login]
    STATUS -->|authenticated + rota publica-only| DEST[Redireciona para /admin/companies ou origem salva]
    STATUS -->|autorizado| RENDER[Renderiza a rota]


### Qualidade e CI (frontend)

| Verificação                   | Ferramenta                             | Onde roda                                    |
| ------------------------------ | ---------------------------------------- | ----------------------------------------------- |
| Lint                           | ESLint                                  | npm run lint / workflow quality.yml         |
| Formatação                     | Prettier                                | npm run format:check / quality.yml          |
| Tipos                          | TypeScript (tsc -b)                   | npm run typecheck / quality.yml             |
| Testes unitários               | Vitest + Testing Library                | npm test / quality.yml                      |
| Cobertura de linhas alteradas  | script próprio (coverage:changed)     | workflow coverage-gate.yml (gate ≥ 80%)       |
| Teste de mutação               | StrykerJS                               | npm run test:mutation (gate de score ≥ 90)    |
| Título de PR                   | Conventional Commits                    | workflow pr-title-lint.yml                    |
| Hooks locais                   | Husky + lint-staged + Commitlint        | pre-commit, commit-msg, pre-push          |

Dados temporários de navegação usam sufixo .mock.ts e prefixo MOCK_, para não serem confundidos com integração real.

## Fluxo de Autenticação (Frontend ↔️ Backend)

Login, registro e refresh de sessão são totalmente integrados ao backend real; os demais domínios seguem mockados no frontend. O token de acesso dura 15 min, o refresh token dura 7 dias e não é rotacionado.

mermaid
sequenceDiagram
    participant U as Usuario
    participant FE as Frontend (useAuth + http.ts)
    participant BE as Backend (LoginUserUseCase)
    participant DB as PostgreSQL

    U->>FE: envia e-mail e senha
    FE->>BE: POST /auth/login
    BE->>BE: valida credenciais (hash Argon2)
    BE->>DB: consulta usuario (Prisma)
    DB-->>BE: dados do usuario
    BE-->>FE: accessToken + refreshToken (JWT) + user
    FE->>FE: persiste tokens em localStorage (biota.auth.*)

    Note over FE,BE: Requisicao autenticada
    FE->>BE: GET/POST ... (Authorization: Bearer accessToken)
    BE-->>FE: 401 Unauthorized
    FE->>BE: POST /auth/refresh (refreshToken)
    BE-->>FE: novo accessToken
    FE->>BE: repete a requisicao original (uma vez)
    BE-->>FE: resposta protegida (guard JwtAuthGuard)


Chamadas 401 concorrentes são coalescidas em uma única chamada de refresh (http.ts), evitando múltiplos refreshes simultâneos. Se o refresh falhar, a sessão é encerrada e o usuário volta para /login.

## Convenção de Commits

Commits seguem *Conventional Commits*, com mensagens curtas, objetivas e em inglês:

text
tipo: descrição da alteração


Principais tipos: feat, fix, chore, docs, refactor, style, test. No frontend, o padrão é validado automaticamente pelos hooks do Commitlint.

## Status

- *Backend*: módulos auth, customers, esg-metrics, sectors e users implementados, com CI de qualidade e build Docker validados a cada PR.
- *Frontend*: arquitetura, navegação e identidade visual prontas; autenticação (login/registro/refresh) já integrada ao backend real. Os demais domínios de negócio (empresas, licenças, obrigações, legislação, indicadores, documentos) ainda usam dados mockados até a integração real ser implementada.
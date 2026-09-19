| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [Configuração](configuração) | [**Arquitetura**](arquitetura) | [Banco de dados](bd) | [Frontend](frontend) | [Backend](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |


Visão Macro
---

O biota-geom é dividido em dois serviços independentes — frontend-biota-geom e backend-biota-geom — que se comunicam via REST utilizando Bearer token (JWT). O backend segue os princípios de Clean Architecture, separando presentation, application, domain e infra, e persiste os dados em PostgreSQL + PostGIS.

Diagrama de Arquitetura
---
<p align="center">
  <img src="https://github.com/user-attachments/assets/3705a6a5-f1ea-4635-861c-6a5d7a29ff94" width="900" /><br/>
  <em>Visão geral da arquitetura — frontend, backend e banco de dados</em>
</p>


Diagrama de Sequência — Login e Requisição Autenticada
---
<p align="center">
  <img src="https://github.com/user-attachments/assets/011b9fee-f9a0-4066-ad17-079f8a246df1" width="900" /><br/>
  <em>Fluxo de login, refresh de token e requisição autenticada</em>
</p>

Diagrama de deploy
---

<p align="center">
  <img src="https://github.com/user-attachments/assets/6dd32df6-9b05-490f-9281-bbb849e71df5" width="900" /><br/>
  <em>Diagrama de deploy</em>
</p>

## Backend — `backend-biota-geom`

API em **Node.js + TypeScript**, construída com **NestJS**, seguindo os princípios de **Clean Architecture**. Cada feature vive em `src/modules/<nome>`, dividida em 4 camadas: `domain` (regras de negócio, sem dependência de framework), `application` (casos de uso), `infra` (implementação com Prisma) e `presentation` (controllers e DTOs HTTP).

- **Módulos atuais:** `auth` (login, registro, refresh token), `users`, `customers` (empresas atendidas pela consultoria), `esg-metrics` (indicadores ESG) e `sectors`.
- **Autenticação:** JWT (`@nestjs/jwt`) com hash de senha via **Argon2** (`@node-rs/argon2`), protegida por `JwtAuthGuard` e rate limiting (`@nestjs/throttler`).
- **Persistência:** **PostgreSQL/PostGIS** via **Prisma ORM** (v7, com `@prisma/adapter-pg`), com migrations versionadas em `prisma/migrations`.
- **Validação:** schemas com **Zod**, documentação automática via **Swagger** (`/docs`).
- **Qualidade:** testes unitários e e2e com **Jest**, testes de mutação com **Stryker**, lint com ESLint/Prettier e hooks de commit via Husky.
- **Deploy:** containerizado com **Docker** (`Dockerfile` + `docker-compose.yml`), pipeline de qualidade e build de imagem via GitHub Actions.

## Frontend — `frontend-biota-geom`

**SPA em React 19 + TypeScript**, criada com **Vite**, seguindo uma organização por *features* (`src/features/<nome>`) além de `pages`, `components` e `services`.

- **Roteamento:** `react-router-dom` v7, com guards `ProtectedRoute` e `PublicOnlyRoute` controlando acesso conforme autenticação.
- **Estado de autenticação:** hook `useAuth` (Zustand), com tokens persistidos em `localStorage` (`authStorage.ts`, `authTokens.ts`) e logout automático por inatividade (`useInactivityLogout`).
- **Comunicação com a API:** camada `services/api`, com um wrapper único `http.ts` (anexa o Bearer token e trata erros) e serviços por domínio (`authApi`, `companiesApi`, `customersApi`, `esgMetricsApi`, `sectorsApi`).
- **UI:** **Tailwind CSS 4** + **shadcn/ui** sobre **Radix UI**, ícones via `lucide-react`.
- **Páginas:** fluxo de autenticação (Login/Registro), área administrativa (Empresas, Indicadores, Legislação) e área da empresa (Dashboard, Documentos, Indicadores, Legislação, Licenças, Obrigações).
- **Qualidade:** testes com **Vitest** + Testing Library, testes de mutação com Stryker, lint/commit padronizados (ESLint, Prettier, Commitlint, Husky).

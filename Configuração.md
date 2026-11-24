| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [**Configuração**](configuração) | [Arquitetura](arquitetura) | [Banco de dados](bd) | [Frontend](frontend) | [Backend](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |

# Configuração

Esta página resume como configurar o ambiente local e quais convenções a equipe segue. Os detalhes completos estão nos READMEs de cada repositório (links no final da página), que são a fonte de verdade.

## Visão geral

| Repositório | Stack |
| :--- | :--- |
| [backend-biota-geom](https://github.com/biota-geom/backend-biota-geom) | Node.js, TypeScript, NestJS, PostgreSQL/PostGIS, Prisma, Docker, Swagger |
| [frontend-biota-geom](https://github.com/biota-geom/frontend-biota-geom) | React 19, TypeScript, Vite, Tailwind CSS 4, shadcn/ui (Radix UI), React Router, Vitest |

## Pré-requisitos

- Node.js 22 ou superior (a versão está em `.nvmrc`; com nvm ou fnm, rode `nvm use` na raiz do projeto)
- npm
- Docker Desktop
- WSL 2, no caso do Windows. Rode todos os comandos no mesmo ambiente (por exemplo, sempre no terminal WSL) para evitar erros em binários como `prisma`, `nest`, `eslint` e `jest`.

## Backend

Instale as dependências e gere o Prisma Client:

```bash
npm install
npm run prisma:generate
```

### Opção 1: tudo com Docker (mais simples)

```bash
npm run docker:up
```

- API: http://localhost:3000
- Swagger: http://localhost:3000/docs

Para parar os containers: `npm run docker:down`.

### Opção 2: modo desenvolvimento (com reload automático)

```bash
npm run db:up           # sobe apenas o banco
npm run prisma:migrate  # aplica as migrations
npm run start:dev       # inicia a API em modo watch
```

Para parar apenas o banco: `npm run db:down`.

### Variáveis de ambiente

Copie o arquivo `.env.example` para `.env` e ajuste os valores. As variáveis são validadas na inicialização; se alguma estiver ausente ou inválida, a aplicação falha com uma mensagem indicando o que está errado.

| Variável | Para que serve |
| :--- | :--- |
| `NODE_ENV` | Ambiente: `development`, `production` ou `test` |
| `PORT` | Porta da API (padrão 3000) |
| `DATABASE_URL` | URL de conexão com o PostgreSQL |
| `TEST_DATABASE_URL` | Banco usado só nos testes de integração e e2e |
| `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET` | Segredos dos tokens (mínimo de 32 caracteres e diferentes entre si) |
| `JWT_ACCESS_TTL` / `JWT_REFRESH_TTL` | Duração dos tokens (ex.: `15m`, `7d`) |
| `JWT_ISSUER` / `JWT_AUDIENCE` | Emissor e audiência dos tokens |
| `AUTH_ALLOWED_EMAIL_DOMAIN` | Único domínio de e-mail autorizado a se cadastrar |
| `CORS_ORIGINS` | Origens autorizadas a chamar a API, separadas por vírgula (deve incluir o endereço do frontend, por padrão `http://localhost:5173`) |

Gere segredos distintos por ambiente (por exemplo, com `openssl rand -base64 48`) e nunca versione o arquivo `.env`. Dentro do Docker Compose, a `DATABASE_URL` aponta para o serviço `postgres` em vez de `localhost`.

### Testes

```bash
npm run test:unit         # unitários
npm run db:up && npm run test:integration   # integração (precisa do banco)
npm run test:e2e          # e2e
npm run test:cov          # cobertura
```

## Frontend

```bash
git clone https://github.com/biota-geom/frontend-biota-geom.git
cd frontend-biota-geom
npm install
npm run dev
```

A aplicação abre em http://localhost:5173.

Scripts principais:

```bash
npm run build           # valida os tipos e gera o build de produção
npm run typecheck       # valida apenas os tipos
npm run lint            # ESLint
npm run format:check    # verifica a formatação (Prettier)
npm run format          # corrige a formatação
npm test                # testes (Vitest)
npm run test:coverage   # testes com cobertura
npm run ui:add -- button  # adiciona um componente do shadcn/ui
```

Para adicionar componentes do shadcn/ui, use sempre `npm run ui:add` e não `npx shadcn add` direto, para que o import gerado fique no padrão do projeto.

## Convenções da equipe

### Commits e Pull Requests

- Os commits seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/), com mensagens curtas e em inglês: `tipo: descrição`.
- Tipos principais: `feat`, `fix`, `chore`, `docs`, `refactor`, `style` e `test`.
- O título do PR também segue esse padrão, pois é usado como mensagem do commit no squash merge. Exemplos: `feat: add login page`, `fix: corrige cálculo de área do polígono`.

### Hooks de pré-commit

Os dois repositórios usam Husky e lint-staged. A cada `git commit`, os arquivos staged são corrigidos com ESLint e formatados com Prettier. Os hooks são instalados automaticamente no `npm install`. Se o ESLint encontrar um erro que não consegue corrigir sozinho, o commit é bloqueado.

### Verificações de CI (GitHub Actions)

No backend, rodam em todo pull request e em todo push na `main`:

- lint (ESLint), formatação (Prettier) e typecheck
- testes unitários, de integração e e2e
- validação do schema do Prisma (`prisma validate`)
- build da imagem Docker
- lint do título do PR
- cobertura mínima dos arquivos alterados (apenas em pull requests)

Para rodar localmente as principais validações do backend: `npm run prisma:generate` e `npm run check`. Antes de abrir um PR, rode também `npm run lint`, `npm run build` e `npm test`.

No frontend, o README também documenta a validação de cobertura das linhas alteradas (`npm run coverage:changed`) e testes de mutação (`npm run test:mutation`). Confira o README para os detalhes dos checks do repositório.

## Referências

- [README do backend](https://github.com/biota-geom/backend-biota-geom#readme)
- [README do frontend](https://github.com/biota-geom/frontend-biota-geom#readme)

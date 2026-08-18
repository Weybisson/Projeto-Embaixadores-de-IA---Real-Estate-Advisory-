# HighSDK — a base do CRM, sem os dados

O **HighSDK** é a cópia íntegra do CRM Highpar Wealth (backend Node/Express/Prisma +
frontend Next.js), **reorganizada nas quatro seções de negócio** e **sem qualquer acesso a
dados**. É o ponto de partida para construir um CRM novo com a arquitetura, as convenções e
as regras já provadas em produção — em vez de reinventar encanamento.

> **O que mudou em relação ao CRM de origem:** cada módulo passou a morar dentro do seu
> domínio (`modules/<domínio>/<módulo>`), as rotas do hub foram agrupadas por seção, e tudo
> que dava acesso a dado real saiu.

---

## 🔒 O que **não** vem junto (por decisão)

| Removido                          | Por quê                                                  |
| --------------------------------- | -------------------------------------------------------- |
| `.env` e `.env` de produção       | Credenciais de banco, e-mail, Azure e integração externa  |
| `data/uploads/`                   | Arquivos enviados por usuários                            |
| `src/inputs/*.xlsx`               | Atas de reunião e registros de atendimento reais          |
| `prisma/scripts/seedUserAreas.ts` | Mapa de e-mails e áreas de pessoas reais                  |
| `node_modules/`, `dist/`, `.next/`| Artefatos de build                                        |

**O que vem:** o `schema.prisma` completo, as **37 migrations** versionadas, o seed de dados
de referência (status, estágios, catálogos e as esteiras padrão) e o `.env.example` com
placeholders. Ou seja: você aplica a estrutura numa base sua, vazia.

---

## 🧭 O que vem pronto

| Camada       | O que está incluído                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| **Backend**  | Express 5 + TypeScript + Prisma 7, **39 módulos**, middlewares de auth/validação/erro/CORS, `AppError`, logger, config validada no boot, Swagger |
| **Frontend** | Next.js (App Router) + TypeScript + Tailwind 4, **10 módulos**, cliente HTTP com tratamento de erro, validação Zod na borda |
| **Visual**   | Paleta institucional, Lora + Manrope, sidebar recolhível, topbar, tokens de cor prontos                    |
| **Testes**   | 616 testes unitários no backend (1 falha herdada do CRM de origem, ver abaixo) e 246 no frontend            |
| **Banco**    | PostgreSQL embutido para o protótipo (`npm run dev:db`) + seed de dados fictícios — nada para instalar       |
| **Regras**   | `AGENTS.md` com as regras obrigatórias (humanos **e** agentes de IA) + `docs/` com a arquitetura completa   |
| **Scaffold** | `templates/` com um módulo backend e um frontend em branco, prontos para copiar e renomear                  |

---

## 📂 Estrutura do repositório

```text
highsdk/
├── README.md              # este arquivo
├── AGENTS.md              # ⚠️ regras obrigatórias — leitura antes de qualquer alteração
├── CLAUDE.md              # aponta para o AGENTS.md
├── .claude/
│   ├── agents/            # 5 subagentes: mentor, arquitetos, guardião, revisor
│   └── skills/            # 5 receitas passo a passo (nova-solucao, modulo-*, validar-regra…)
├── docs/                  # documentação técnica do SDK
│   ├── getting-started.md # do clone ao primeiro endpoint no ar
│   ├── architecture.md    # arquitetura backend + frontend e o porquê de cada decisão
│   ├── domains.md         # as 4 seções e o mapa de todos os módulos
│   ├── design-system.md   # identidade visual: tokens, componentes e o que ainda falta
│   ├── new-module.md      # passo a passo para criar um módulo novo
│   ├── best-practices.md  # boas práticas de código, nomenclatura e revisão
│   ├── api-conventions.md # contrato externo: HTTP, erros, paginação, idioma
│   ├── database.md        # regras de Prisma, migrations, soft delete e `onDelete`
│   └── testing.md         # estratégia e escopo de testes
├── instrucoes/            # kit do Embaixador: guia, stack, regras, Canvas, checklists
├── guias/                 # explicações mais fundas (arquitetura, segurança, IA, papéis)
├── exemplos/              # módulos comentados, do backend e do frontend
├── manuais/               # PDFs de apoio (instalação do Node, manual Highpar)
├── storybook/             # catálogo da marca institucional
├── backend/               # API REST (Node + Express + Prisma) — tem o seu próprio AGENTS.md
├── frontend/              # aplicação Next.js (App Router) — tem o seu próprio AGENTS.md
└── templates/             # scaffolds copiáveis de módulo (backend e frontend)
```

O catálogo dos agentes e das skills, com quando chamar cada um, está em
[`guias/08-agentes-e-skills.md`](guias/08-agentes-e-skills.md).

---

## 🧩 As quatro seções

Em vez de dezenas de módulos soltos em `modules/`, cada módulo mora dentro da seção de
negócio a que pertence:

```text
modules/
├── registration/   → Cadastro      (quem é a pessoa/empresa)        17 módulos
├── opportunity/    → Oportunidade  (funil, contrato e dinheiro)     12 módulos
├── management/     → Gestão        (quem opera e como se configura)  5 módulos
└── task/           → Tarefas       (o que fazer e o que já foi feito) 5 módulos
```

| Seção            | Pasta          | Telas                                          | Pergunta que responde                             |
| ---------------- | -------------- | ---------------------------------------------- | ------------------------------------------------- |
| **Cadastro**     | `registration` | `/contatos`                                    | _Com quem eu falo?_                               |
| **Oportunidade** | `opportunity`  | `/jornadas`, `/esteiras`, `/financeiro`        | _Onde está o dinheiro e em que etapa ele está?_   |
| **Gestão**       | `management`   | `/painel`, `/configuracoes`                    | _Quem usa o sistema e como ele está configurado?_ |
| **Tarefas**      | `task`         | `/atividades`, `/solicitacoes`                 | _O que precisa acontecer, por quem e até quando?_ |

**As URLs não mudaram.** No frontend a divisão aparece por _route groups_ do Next
(`app/(hub)/(cadastro)/contatos`), que agrupam a pasta sem entrar no endereço.

> **Por que as pastas estão em inglês?** Identificadores de código são sempre em inglês
> (regra 12 do `AGENTS.md`); rótulos, URLs e textos de tela são sempre em português.
> O mapa completo módulo ↔ seção está em [`docs/domains.md`](docs/domains.md).

---

## 🚀 Começando

Três terminais, e o CRM abre com dados fictícios — **sem instalar Postgres nem subir Docker**.
Os três são serviços: cada comando abaixo fica rodando no seu próprio terminal até você
encerrar com `Ctrl+C`. Suba na ordem.

**Terminal 1 — banco (fica rodando)**

```bash
cd backend && npm install && cp .env.example .env && npm run dev:db
```

**Terminal 2 — API na porta 3001 (fica rodando)**

```bash
cd backend && npm run prisma:generate && npm run db:setup && npm run dev
```

**Terminal 3 — interface na porta 3000 (fica rodando)**

```bash
cd frontend && npm install && cp .env.local.example .env.local && npm run dev
```

Acesse `http://localhost:3000`. O hub abre sem login (`AUTH_DISABLED=true`).

O `dev:db` **não é um comando que roda e sai**: ele sobe um PostgreSQL de verdade embutido no
Node ([PGlite](https://pglite.dev)) e o publica na porta do `DATABASE_URL`. É o servidor de
banco do ambiente — fechar esse terminal derruba o banco e a API passa a responder erro.
Mesmo motor, mesmas migrations, mesmo `provider = "postgresql"`; só não exige instalação.

O `db:setup` (migrations + seed + demonstração) é **só na primeira vez**. Os dados ficam em
`backend/prisma/.pglite/` e sobrevivem a reinícios: nas próximas vezes o Terminal 2 é apenas
`npm run dev`. Apagar a pasta `.pglite/` zera o banco e aí você repete o `db:setup`.

> **Quer dois terminais em vez de três?** Use um Postgres de servidor — ele fica de pé sozinho,
> fora dos seus terminais. Suba o container uma vez, aponte a `DATABASE_URL` para ele e
> **apague o `DATABASE_POOL_MAX`** do `.env` (esse limite de 1 conexão existe só por causa do
> banco embutido). Detalhes em [`docs/getting-started.md`](docs/getting-started.md#2-subir-um-banco).

Os dados de demonstração são **inequivocamente fictícios** (pessoas inventadas, e-mails em
`@exemplo.local`) e o seed se recusa a rodar fora de um banco local.

Se algo não subir, comece pela tabela de problemas comuns em
[`docs/getting-started.md`](docs/getting-started.md#-problemas-comuns) — ela cobre os erros
típicos do banco embutido (`unnamed prepared statement does not exist`, `portal "" does not
exist`) e os de configuração.

---

## 📏 Antes de escrever a primeira linha

1. Leia [`AGENTS.md`](AGENTS.md) — regras que valem para humanos **e** para agentes de IA.
2. Leia [`docs/architecture.md`](docs/architecture.md) — entenda a fronteira entre módulos.
3. Leia [`docs/domains.md`](docs/domains.md) — descubra em qual seção a sua feature nasce.
4. Vai mexer em tela? Leia [`docs/design-system.md`](docs/design-system.md).
5. Só então crie o módulo, seguindo [`docs/new-module.md`](docs/new-module.md).

`backend/AGENTS.md` e `frontend/AGENTS.md` continuam valendo para o dia a dia de cada
aplicação (regras de API, banco, unicidade de CPF/e-mail, status por estágio). Onde houver
conflito sobre **onde o código mora**, vale o `AGENTS.md` da raiz.

---

## 🧱 Filosofia

- **Módulo é a unidade de mudança.** Apagar uma feature deve ser apagar uma pasta.
- **A borda valida, o miolo confia.** Zod na entrada; services recebem dados já normalizados.
- **Erro é contrato.** Toda falha esperada é um `AppError` com `code` estável.
- **O externo é português, o interno é inglês.** Sem vazamento nos dois sentidos.
- **Nada de mágica.** Preferimos código explícito e legível a abstração esperta.

---

## ⚠️ Dívida herdada, declarada

A cópia é fiel — inclusive no que está torto. Estes pontos estão documentados para serem
corrigidos, não copiados:

1. **Cinco imports cruzados entre módulos** (ciclo entre `journeys`, `activities` e
   `solicitacoes`) — ver [`docs/domains.md`](docs/domains.md).
2. **Duas formas de módulo no backend:** `routes.ts` + `controllers/` (canônica) e
   `routes/` + `presenters/` (cinco módulos legados).
3. **Componentes duplicados no frontend:** `Card`, `Badge`, `EmptyState` e afins existem em
   versão local em vários módulos, em vez de `shared/components/ui/`.
4. **Um teste unitário vermelho, herdado:** `cpfMatchKey` em
   `management/reports/tests/unit/commissionReportCalc.test.ts` espera `'12345678900'` para a
   entrada `'012.345.678-90'`, mas a implementação normaliza para `'1234567890'` (a máscara
   tem 11 dígitos e o `BigInt` come o zero à esquerda). A asserção é que está errada — o
   mesmo teste falha no CRM de origem. Corrija a expectativa antes de usar a suíte como
   portão de qualidade.

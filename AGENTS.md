# ⚠️ Regras Obrigatórias do HighSDK

Estas regras valem para **qualquer pessoa ou agente de IA** que altere código neste repositório.
Elas têm prioridade sobre preferências pessoais e sobre hábitos trazidos de outros projetos.

---

## 📖 Leitura obrigatória antes de qualquer alteração

Antes de criar, editar, mover, renomear ou remover qualquer arquivo:

1. Ler este `AGENTS.md` por completo.
2. Ler `docs/architecture.md` por completo.
3. Ler `docs/domains.md` para identificar **em qual dos quatro domínios** a mudança nasce.

Para qualquer alteração de interface (tela, componente, cor, espaçamento), ler também
`docs/design-system.md` por completo antes de escrever a primeira linha de JSX.

Para qualquer tarefa que toque o banco de dados (tabelas, colunas, enums, índices, relações),
ler também `docs/database.md` por completo antes de prosseguir.

Se essas leituras não ocorrerem, nenhuma alteração deve ser feita.

## 🔁 Ordem de trabalho obrigatória

1. Confirmar a leitura dos arquivos acima.
2. Identificar o domínio (Cadastro / Oportunidade / Gestão / Tarefas) e o módulo alvo.
3. Planejar a alteração respeitando a arquitetura documentada.
4. Só então aplicar mudanças no código.
5. Rodar as validações de qualidade antes de considerar o trabalho concluído.

---

## 🏗️ Regras de arquitetura

### 1. Domínio antes de módulo

- Todo módulo mora dentro de um dos quatro domínios: `registration/`, `opportunity/`,
  `management/`, `task/`.
- Não criar módulo diretamente em `modules/`. Não criar um quinto domínio sem decisão
  explícita registrada em `docs/domains.md`.
- Se a feature não couber em nenhum domínio, **pare e pergunte** — provavelmente ela é
  uma extensão de um domínio existente, não um domínio novo.

### 2. Isolamento de módulos (Bounded Contexts)

- Todo código de domínio vive em `modules/<domínio>/<módulo>/`.
- **Regra de Ouro do Import:** um módulo **nunca** importa arquivos internos de outro
  módulo — nem dentro do mesmo domínio. Isso inclui `services/`, `repositories/`,
  `hooks/` e qualquer caminho profundo.
- O caminho padrão para compartilhar é **promover o código para `shared/`**.
- A única exceção é o **contrato público** de outro módulo (o `index.ts`, no frontend),
  e ainda assim apenas para itens de apresentação já publicados. Se você precisa da
  regra de negócio de outro módulo, ela deveria estar em `shared/`.
- Alterações internas de um módulo não podem quebrar outro módulo.

### 3. Contrato público via `index.ts` (frontend) e `routes.ts` (backend)

- **Frontend:** cada módulo expõe um `index.ts` com o que é público. Importar
  `@/modules/registration/contacts` — nunca `@/modules/registration/contacts/hooks/useX`.
- **Backend:** o único ponto de entrada de um módulo é o seu `routes.ts`, registrado no
  agregador `src/api/app.ts`.
- Refatoração interna é livre desde que o contrato público não mude.

### 4. Camadas do backend (fluxo único de dependência)

```text
routes.ts → controllers/ → services/ → repositories/ → Prisma
                ↑              ↑
             schemas/       shared/
```

- **`routes.ts`**: define endpoints, middlewares e validação. Sem regra de negócio.
- **`controllers/`**: traduz HTTP ↔ domínio (`snake_case` externo ↔ `camelCase` interno).
  Sem acesso ao Prisma, sem regra de negócio.
- **`services/`**: casos de uso e regras de negócio. Não conhece `req`/`res` nem Prisma.
- **`repositories/`**: único lugar que fala com o Prisma. Expõe operações de negócio
  inteiras, não primitivas soltas.
- Pular camada é proibido (ex.: controller chamando repository direto).

### 5. Camadas do frontend

- **`app/`** é só casca de rota: importa a view do módulo e renderiza. Sem regra de negócio.
- **`components/`** do módulo: UI com comportamento e estado do domínio.
- **`shared/components/ui/`**: componentes puros, stateless e agnósticos de domínio.
- **`services/`**: fala com a API; **`schemas/`**: valida a resposta; **`hooks/`**: estado local.
- Componente nunca chama `fetch` direto — sempre pelo service do módulo.

### 5.1 Identidade visual (obrigatório)

- **Nunca escreva cor literal** (`#142844`, `bg-slate-900`, `text-red-600`) em componente.
  Use os tokens: `crm-primary`, `crm-gold`, `crm-overdue`, `destructive`, `success`,
  `muted-foreground`, `border`.
- A marca é personalizada só no `app/globals.css` — no bloco `:root` **e** no `@theme inline`
  (são dois; ver `docs/design-system.md`). Se personalizar exigir tocar em componente, o
  componente está errado.
- Toda tela nova usa `<Topbar title subtitle actions />` (`app/(hub)/_components/`) seguida
  do respiro padrão `px-7 py-6`. Não crie cabeçalho próprio — telas antigas que fazem isso
  são dívida, não exemplo.
- Reutilize o que existe em `shared/components/ui/`: `Button`, `Field` (+ `TextInput`,
  `Select`, `TextArea`) e `Modal`. Criar um botão do zero é violação.
- `Card`, `Badge`, `TableShell` e os estados (`Loading`/`Error`/`Empty`) **ainda não existem
  em `shared/`** — hoje cada módulo tem a sua cópia. Ao precisar de um deles pela segunda
  vez, promova para `shared/components/ui/` em vez de copiar uma terceira.
- **Uma ação `primary` por tela.** As demais são `outline` ou `ghost`.
- Vermelho (`destructive`) é **só** erro e exclusão. Atraso usa `crm-overdue`.
- Toda coluna de número, moeda, data ou documento leva a classe `tnum`.
- Escalas fixas de raio, espaçamento, sombra e texto: ver `docs/design-system.md`.
- Acessibilidade mínima: `label` associado, `aria-label` em botão de ícone, `role="alert"`
  em erro, `aria-current` no item ativo, foco visível preservado.

### 6. `shared/` é para código verdadeiramente reutilizável

- Só entra em `shared/` código agnóstico, estável e usado por 2+ módulos.
- Estrutura fixa: `shared/config`, `shared/database`, `shared/errors`, `shared/logger`,
  `shared/utils`, `shared/lib`, `shared/components/ui`, `shared/hooks`, `shared/types`.
- Proibido criar pastas genéricas soltas em `shared/`.
- Helper específico de um domínio fica em `modules/<domínio>/<módulo>/utils/`.

### 7. Validação na borda com Zod (obrigatório)

- Toda entrada externa (body, params, query, headers, formulário, `localStorage`, resposta
  de API) é validada com Zod antes de virar lógica de negócio.
- **Backend:** schemas em `modules/*/*/schemas/`, aplicados pelo middleware `validateRequest`.
- **Frontend:** schemas em `modules/*/*/schemas/`, aplicados no service ao receber a resposta.
- Services e componentes recebem dados **já validados e normalizados**. Não repetir validação
  estrutural nas camadas internas.

### 8. Tratamento de erros padronizado

- Erro esperado/de negócio = `AppError` com `statusCode`, `code` e `message`.
- Controllers e rotas **não** montam resposta de erro manualmente: lançam ou chamam `next(error)`.
- O middleware global é o único que formata a resposta (`success: false` + objeto `error`).
- Erro inesperado nunca vaza stack trace, SQL, token, senha ou configuração interna.
- O middleware de erro é sempre o **último** registrado no `app.ts`.

### 9. Atomicidade em múltiplas escritas

- Todo fluxo que escreve em mais de uma tabela deve ser atômico: um único método do
  repository rodando dentro de `prisma.$transaction`.
- Services nunca encadeiam duas chamadas de repository que escrevem.
- _Nested writes_ do Prisma já são atômicos e dispensam `$transaction` explícito.

### 10. Testes unitários obrigatórios

- Toda função exportada e reutilizável (service, schema, util, hook) precisa de teste unitário.
- Local obrigatório: `modules/<domínio>/<módulo>/tests/unit/`.
- Padrão de arquivo: `*.test.ts` / `*.test.tsx`.
- Repositories são substituídos por mocks em memória — teste unitário não toca o banco.

### 11. Reaproveitamento e SRP

- Antes de escrever código novo, verificar se já existe equivalente no módulo ou em `shared/`.
- Regra repetida em 2+ pontos vira `util`, `service` ou `hook`.
- Cada função, hook, service e componente tem **uma** responsabilidade clara.
- Sinal de violação: função longa com várias regras, componente que busca dados e ainda
  concentra lógica complexa, service que formata texto de UI.

### 12. Idioma: inglês no código, português para o usuário

- **Inglês:** nomes de variáveis, funções, classes, tipos, enums, arquivos e pastas;
  comentários técnicos e logs internos.
- **Português:** tudo que o usuário final lê — rótulos, textos de tela, placeholders,
  mensagens de erro, validação, sucesso e estados vazios.
- **Contrato externo da API:** português, com campos em `snake_case`.
- **Interno:** inglês, em `camelCase` (ou `PascalCase` para classes/tipos).
- Não misturar: o interno nunca vaza para o contrato externo e vice-versa. A conversão é
  explícita, na borda (controller).

### 13. Acentuação correta em português

- Todo texto em português — documentação, comentários, mensagens ao usuário, commits —
  usa a acentuação correta. Não omitir acentos por conveniência (`acao`, `gestao`, `sao`).
- Não se aplica a identificadores de código, que seguem a regra 12.

### 14. Legibilidade acima de esperteza

- Funções curtas, fluxo linear, nomes semânticos, baixa complexidade condicional.
- Comentar **por que**, nunca **o que** o código já mostra.
- Manter o estilo do arquivo que você está alterando.

### 15. Governança da documentação

- Alterou a arquitetura? Atualize `docs/architecture.md` **e** revise este `AGENTS.md` na
  mesma entrega.
- Criou/alterou/removeu rota? Atualize a documentação da API e o Swagger na mesma entrega.
- Alterou o schema do banco? Atualize `docs/database.md` na mesma entrega.

---

## 🌐 Regras de API

1. Paths de rota **sempre em inglês** (`/contacts`, `/opportunities/:id/stage`).
2. Corpos, respostas, campos e mensagens externas em **português com `snake_case`**.
3. `PUT` e `PATCH` são **merge parcial**: campo ausente (`undefined`) fica inalterado;
   campo enviado como `null` limpa o valor; listas enviadas substituem a lista inteira.
   Nunca sobrescrever o recurso por completo a partir de uma atualização parcial.
4. `DELETE` é **soft delete** (`deletedAt`). Leituras e listagens ignoram registros
   com `deletedAt` preenchido. Hard delete só com pedido e justificativa explícitos.
5. Toda rota `POST`, `PUT` e `PATCH` documenta no Swagger, na `description`, os blocos
   `**Campos obrigatórios:**` e `**Campos opcionais:**` em `snake_case`.
6. Toda rota que expõe erro documenta os `status_code`, `code`, `message` e `details` possíveis.
7. Listagens são paginadas e devolvem o objeto `paginacao`
   (`pagina`, `por_pagina`, `total`, `total_paginas`).
8. Nunca entregar alteração de API sem verificar se a documentação ficou consistente.

Detalhes e exemplos: [`docs/api-conventions.md`](docs/api-conventions.md).

---

## 🗄️ Regras de banco de dados

1. Toda mudança estrutural passa por `prisma/schema.prisma` + migration versionada.
2. Nunca aplicar SQL manual no banco para mudar estrutura ou dados.
3. Nunca modificar, renomear ou remover migrations já criadas — ajuste é migration nova.
4. **Perguntar ao usuário antes** de executar qualquer comando que aplique migration
   (`migrate dev`, `migrate deploy`, `db push`, `db execute`).
5. Toda relação declara `onDelete` explicitamente (posse = `Cascade`; referência opcional =
   `SetNull`; referência obrigatória = `Restrict`).
6. Bancos externos mantidos por outros sistemas são **somente leitura**: nunca criar
   migrations nem escrever neles.

Detalhes: [`docs/database.md`](docs/database.md).

---

## ✅ Validação obrigatória antes de finalizar

```bash
npm run lint && npm run format:check && npm test
```

1. Corrigir **todos** os erros e avisos. Sem exceções.
2. **Proibido** silenciar problema: nada de `eslint-disable`, `@ts-ignore`,
   `@ts-expect-error`, `prettier-ignore` ou entradas no `.prettierignore` para arquivos
   que você criou/alterou. Se o lint acusa, existe um problema real — refatore.
3. Se uma validação não puder ser executada por limitação de ambiente, informe claramente
   qual comando ficou pendente e por quê.
4. Não finalizar deixando erro conhecido de lint, formatação ou teste.

---

## 🚨 Checklist antes de cada entrega

- [ ] Li `AGENTS.md`, `docs/architecture.md` e `docs/domains.md`
- [ ] A mudança está no domínio correto (Cadastro / Oportunidade / Gestão / Tarefas)
- [ ] Nenhum import cruzado entre módulos (só via `shared/`)
- [ ] Contrato público respeitado (`index.ts` no frontend, `routes.ts` no backend)
- [ ] Camadas respeitadas (nenhum atalho controller → repository)
- [ ] Toda entrada externa validada com Zod na borda
- [ ] Erros de negócio usando `AppError` com `code` estável
- [ ] Escritas em múltiplas tabelas dentro de uma transação
- [ ] Testes unitários criados/atualizados em `tests/unit/`
- [ ] Sem duplicação evitável; cada unidade respeita SRP
- [ ] Nenhuma cor literal na interface: só tokens do design system
- [ ] Tela nova usa `Topbar` e reaproveita `Button`, `Field` e `Modal` de `shared/components/ui/`
- [ ] Código em inglês; texto do usuário em português com acentuação correta
- [ ] `PUT`/`PATCH` fazem merge parcial; `DELETE` faz soft delete
- [ ] Swagger e `docs/` atualizados quando a API ou o schema mudaram
- [ ] `npm run lint`, `npm run format:check` e `npm test` passando

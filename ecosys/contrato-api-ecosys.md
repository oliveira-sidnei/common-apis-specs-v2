# Solvinn · Contrato da API do Ecosys (para o back-end)

**Fonte oficial: este repositório** (`ecosys/contrato-api-ecosys.md` e `ecosys/openapi.yaml`), importado em 09/12/2026 da cópia de 08/12/2026. A cópia no Drive e a versão no Claude (https://claude.ai/artifact/8ZNgiAXf7Mgf5b6haNJ32R) deixam de ser a fonte. Mudou o contrato? Abra um PR aqui alterando os dois arquivos e o `CHANGELOG.md`.

## Objetivo

O back-end precisa entregar **27 endpoints REST em JSON** para o Ecosys funcionar sem mudar o front. O Ecosys cobre a área da conta: acesso, Home, Meus dados, Minha conta (plano e faturas) e notificações. Os campos e o fluxo foram aprovados pelo PO; o layout ainda muda, mas isso não afeta este contrato.

O front em Flutter já fala com esta API. Hoje ele roda com dados fake (`USE_MOCK=true`) e, para trocar pela API real, basta `USE_MOCK=false` e `API_URL` no `.env`. Por isso, **nomes de campo, tipos, formatos, rotas e status HTTP deste documento são o contrato**: se o back mudar algo, o front quebra na leitura.

**Os nomes seguem o banco.** Os campos do JSON têm os nomes das colunas do schema `ecosys` no Supabase, e cada modelo diz de qual tabela e coluna vem cada campo. O banco foi revisado em `docs/revisao-banco-ecosys.md` (versão viva em https://claude.ai/artifact/H24gNSEjEKLGGJDxTqqWtV): os itens **B1 a B6** de lá precisam entrar no banco para este contrato fechar, e cada um aparece aqui onde faz falta.

**Para a IA do back-end:** trate cada tabela de modelo como a fonte da verdade do JSON. Gere os DTOs com estes nomes exatos (`snake_case`), respeite quais campos podem vir `null` e devolva os erros no envelope da seção Convenções. A linguagem e a estrutura interna (Java, Spring, Supabase) ficam a critério do back. Onde houver **Decisão em aberto**, implemente o padrão indicado e avise o front.

## Convenções

Todas as rotas valem para todos os endpoints e partem da base `API_URL` (padrão no front: `http://localhost:8080/api`).

| Tema | Regra |
| --- | --- |
| Formato | JSON em UTF-8, `Content-Type: application/json` na ida e na volta |
| Rotas | em inglês, minúsculas e com hífen, no padrão das rotas do protótipo do PO (ex.: `/auth/forgot-password`, `/account/invoices`). Os links que o back monta para o front também: `/set-new-password/<token>` e `/invite/<token>` |
| Nomes de campo | `snake_case` em inglês, **iguais às colunas do banco** (ex.: `first_name`, `account_sys_id`, `next_due_date`). Campo calculado ou de outra tabela tem nome próprio, indicado no modelo |
| Ids | `string` com o UUID do banco. O front nunca converte id para número |
| Data e hora | ISO 8601 com fuso, ex.: `2026-12-07T14:30:00-03:00` ou `...Z` (colunas `timestamptz`) |
| Só data | `YYYY-MM-DD`, ex.: `2026-12-10` (colunas `date`: `next_due_date`, `period_start`, `period_end`, `due_date`) |
| Dinheiro | inteiro em **centavos**, campo terminado em `_cents` (R$ 89,90 = `8990`). Nunca decimal. O banco guarda em `numeric` ou em centavos (B3), nunca em `real` |
| Enums | `string` em **maiúsculas**, iguais aos enums do banco (ex.: `PAYABLE`, `SERVICE_DESK`) |
| Códigos de validação | em `validationErrors`, também em maiúsculas: `REQUIRED`, `INVALID`, `WEAK`, `INCORRECT`, `BELOW_USAGE` |
| Campo opcional | pode vir `null` ou ausente; obrigatório nunca vem `null` (o front falha na leitura) |
| E-mail | comparado sem diferenciar maiúscula; guardar com `trim` e em minúsculas |
| Arquivos | o banco guarda o caminho (`photo_path`, `file_path`); a API devolve uma URL que o front abre (`photo_url`, `file_url`), assinada se o bucket for privado |
| Respostas sem corpo | `204 No Content` (ou `200` com corpo vazio) |

**Autenticação.** Toda rota marcada com 🔒 exige `Authorization: Bearer <access_token>`. A conta da requisição é sempre a dona do token: nenhuma rota recebe o id do usuário logado. Token inválido ou vencido responde `401`. Se a conta foi desativada, responda `403` com `"action": "LOGOUT"`, e o front encerra a sessão na hora.

**Envelope de erro.** Todo erro (4xx e 5xx) volta neste formato. O front lê `message`, `validationErrors` e `action`:

```json
{
  "timestamp": "2026-12-07T14:30:00Z",
  "status": 422,
  "error": "VALIDATION",
  "message": "Senha atual incorreta.",
  "path": "/api/users/me/password",
  "action": "NONE",
  "validationErrors": { "current_password": "INCORRECT" }
}
```

- `validationErrors`: objeto `campo → código`. As chaves são os nomes de campo do corpo (`snake_case`); o front decide a tela pela **chave** e pelo código, não pelo texto.
- `action`: `LOGOUT`, `REDIRECT` ou `NONE`.
- `message`: frase curta em português, pode aparecer para o usuário.

**Como o front lê cada status.** Use estes status, porque cada um leva a uma tela diferente:

| Status | O front entende | Exemplo |
| --- | --- | --- |
| `400` ou `422` | dado inválido, olha `validationErrors` | código do cadastro errado, senha atual incorreta |
| `401` | sem sessão ou e-mail e senha errados | login com senha errada |
| `403` | sem permissão | mexer no plano de organização que não é sua |
| `404` | não existe, ou link vencido ou já usado | convite usado, link de nova senha vencido |
| `409` | conflito | e-mail já cadastrado |
| `5xx` | erro do servidor, mensagem genérica | — |

**Atenção:** um erro de dado com a conta logada (como "senha atual incorreta") **nunca** pode ser `401`. O front trataria como sessão vencida e tiraria a pessoa do sistema.

## Fluxo de acesso

```mermaid
flowchart TD
  CC["Criar conta<br/>A8, A9 e A10"] -- conta criada --> EN["Entrar<br/>A11, A12 e A1, em 3 passos"]
  ES["Esqueci a senha<br/>A4, link por e-mail"] -- link no e-mail --> NS["Nova senha<br/>A5, token de uso único"]
  NS -- senha trocada --> EN
  EN -- sempre cai na Home --> HO["Home da conta (C1)<br/>Meus dados · Minha conta · Notificações"]
  HO -- "Entre por aqui! (C5)" --> SI["Sistema da organização<br/>fora deste contrato"]
  CV["Convite por e-mail<br/>A6 e A7, define a senha"] -- "sessão direta (A7)" --> SI
```

Criar conta e nova senha terminam no login, sem abrir sessão. O login sempre leva à Home da conta, e de lá "Entre por aqui!" (C5) leva ao sistema. Só o aceite do convite devolve a sessão já dentro da organização e entra direto.

## Autenticação e acesso

O login tem **3 passos**, como no protótipo do PO: o e-mail, o código de 6 dígitos enviado para o e-mail e a senha. O telefone é só dado de contato. Os modelos `Session`, `User`, `Membership` e `Invite` estão em Modelos. Tabelas: `user`, `pin_code` e `invite_code` (com B1 e B2).

| # | Método e rota | 🔒 | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- | --- |
| A11 | `POST /auth/login/code` | não | `{email}` | `204` | `404` não há conta com o e-mail |
| A12 | `POST /auth/login/verify` | não | `{email, code}` | `204` | `422` `{code: "INVALID"}` |
| A1 | `POST /auth/login` | não | `{email, code, password}` | `200` `Session` | `401` senha errada; `422` `{code: "INVALID"}` código vencido ou já usado |
| A2 | `GET /auth/me` | sim | — | `200` `User` | `401` sessão vencida |
| A3 | `POST /auth/logout` | sim | — | `204` | — |
| A4 | `POST /auth/forgot-password` | não | `{email}` | `204` | — |
| A5 | `POST /auth/set-new-password` | não | `{token, password}` | `204` | `404` link vencido ou já usado; `422` `{password: "WEAK"}` |
| A6 | `GET /invites/{token}` | não | — | `200` `Invite` | `404` convite inválido ou já usado |
| A7 | `POST /invites/{token}/accept` | não | `{password}` | `200` `Session` com `membership` | `404` convite inválido ou já usado; `422` `{password: "WEAK"}` |
| A8 | `POST /auth/register/code` | não | `{first_name, last_name, email}` | `204` | `409` e-mail já cadastrado |
| A9 | `POST /auth/register/verify` | não | `{email, code}` | `204` | `422` `{code: "INVALID"}` |
| A10 | `POST /auth/register` | não | `{first_name, last_name, email, code, password}` | `204` | `409` e-mail já cadastrado; `422` `{code: "INVALID"}` ou `{password: "WEAK"}` |

**Regras de cada um:**

- **A11, A12 e A1 Entrar, em 3 passos.** A11 manda um código de **6 dígitos** para o e-mail; e-mail sem conta devolve `404`, e o front oferece criar conta. Pedir de novo (o front libera o "Reenviar código" a cada 60 s) invalida o código anterior. A12 confere o código sem gastá-lo. A1 confere o código de novo e a senha: senha errada é `401` e **não gasta** o código, para a pessoa tentar de novo; o sucesso gasta o código (`used_at`) e devolve o `access_token`, o `refresh_token` e o usuário, sem `membership`. Código vencido ou já usado no A1 é `422` com a chave `code`, e o front volta para o passo do código. O front pede `GET /auth/me` ao reabrir o app para saber se a sessão continua valendo.
- **A3 Sair.** Invalida o token no servidor; o front apaga os tokens de qualquer jeito.
- **A4 Esqueci a senha.** Responde `204` **exista ou não** a conta, para não revelar quais e-mails estão cadastrados. Só quem tem conta recebe o e-mail, com o link `<URL do front>/set-new-password/<token>` (tabela de nova senha, B1). O token vale **uma vez** e precisa expirar (sugestão: 1 hora); pedir de novo invalida o anterior.
- **A5 Nova senha.** Troca a senha da conta dona do token e consome o token. Não abre sessão: o front manda a pessoa para o login.
- **A6 e A7 Convite.** O administrador convida pelo sistema: o back cria o `user` (sem senha, se a pessoa não tinha conta), o `account_sys_user` com o perfil e o `invite_code` ligado a ele (B2), e manda o link `<URL do front>/invite/<token>`. A6 mostra para quem é o convite, antes de pedir a senha. A7 define a senha, marca `first_access_at`, consome o token e já devolve a sessão **dentro da organização do convite** (`membership` preenchido): a pessoa entra direto.
- **A8 a A10 Criar conta, em 3 passos.** A8 manda um código de **6 dígitos** para o e-mail. A9 confere o código sem gastá-lo. A10 confere o código de novo, cria o `user` e gasta o código. Não abre sessão: depois de criar, o front leva ao login. A conta criada **não tem organização** (C1 devolve `[]`) e só vê a Home da conta até ser incluída numa organização.

**Senha forte** (A5, A7, A10 e C4). O back precisa validar a mesma regra do front: no mínimo **8 caracteres**, com **1 maiúscula, 1 minúscula, 1 número e 1 especial entre `@ # % & !`**, sem espaços. Regex usada no front: `^(?=.*[A-Z])(?=.*[a-z])(?=.*\d)(?=.*[@#%&!])(?!.*\s).{8,}$`. Senha fora da regra: `422` com `{"password": "WEAK"}` (no C4, a chave é `new_password`).

Exemplo da resposta de A7 (no A1, `membership` vem `null`):

```json
{
  "access_token": "eyJhbGciOi...",
  "refresh_token": "eyJhbGciOi...",
  "user": {
    "id": "6f1c2b0e-...",
    "first_name": "Paula",
    "last_name": "Rocha",
    "email": "paula@friobom.com.br",
    "photo_url": null
  },
  "membership": {
    "account_sys_id": "9a7d...",
    "organization_name": "Transportadora Frio Bom",
    "sys_name": "Solvinn",
    "profile_type": "MANAGER",
    "profile_description": "Administrador",
    "permissions": ["USERS", "REPORTS"]
  }
}
```

## Conta: Home e Meus dados

Depois de todo login com e-mail e senha, a pessoa cai na Home da conta: um card por organização de que faz parte, com "Entre por aqui!". Meus dados edita o nome e troca o e-mail e a senha. Todas as rotas exigem sessão.

| # | Método e rota | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- |
| C1 | `GET /auth/me/organizations` | — | `200` lista de `AccountOrganization` | — |
| C2 | `PATCH /users/me` | `{first_name, last_name}` | `200` `User` atualizado | `422` `{first_name: "REQUIRED"}` ou `{last_name: "REQUIRED"}` |
| C3 | `PUT /users/me/email` | `{email}` | `200` `User` atualizado | `409` e-mail de outra conta; `422` `{email: "INVALID"}` |
| C4 | `PUT /users/me/password` | `{current_password, new_password}` | `204` | `422` `{current_password: "INCORRECT"}`; `422` `{new_password: "WEAK"}` |
| C5 | `POST /auth/organizations/{account_sys_id}/enter` | — | `200` `Session` com `membership` | `403` a pessoa não está na organização ou está desativada |

- **C1 Organizações da conta.** As linhas de `account_sys_user` da pessoa que estão ativas, com o `account_sys` e o `sys` de cada uma. Lista vazia `[]` para a conta criada pelo cadastro. O nome é o atual: se o dono renomear a organização em Minha conta, a Home mostra o nome novo.
- **C2 Nome.** Nome e sobrenome separados, como no formulário e no banco. Os dois são obrigatórios (`NOT NULL` no `user`).
- **C3 E-mail.** O e-mail é o login. Devolve `409` se outra conta já usa o endereço; o próprio e-mail atual não é conflito. Não há confirmação por código nesta versão.
- **C4 Senha.** Senha atual errada é `422` com a chave `current_password`, **nunca `401`**. A nova segue a regra de senha forte.
- **C5 Entrar na organização.** O "Entre por aqui!" do card. Devolve uma sessão nova, com tokens válidos só para aquela organização, e o `membership` com o perfil e as permissões. Marca `first_access_at` no primeiro acesso. As rotas do sistema (fora deste contrato) usam esse token.

A disponibilidade da atendente (`disponivel`, `pausa`, `offline`) saiu deste contrato: é do sistema, não do Ecosys, e vai no contrato do sistema.

## Assinatura: Minha conta, plano e faturas

A assinatura pertence à **conta que contratou** (`account`, com o dono em `account_owner`), não à organização: uma conta pode contratar várias organizações (`account_sys`), e cada uma tem o seu plano. Quem não contratou nada recebe listas vazias e `404` no contratante, e o front mostra a tela vazia. Todas as rotas exigem sessão e só enxergam o que é da conta do token.

| # | Método e rota | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- |
| P1 | `GET /account/plans` | — | `200` lista de `Plan` | — |
| P2 | `GET /account/plans/{account_sys_id}/prices` | — | `200` `PriceTable` | `404` plano não é da conta |
| P3 | `PUT /account/plans/{account_sys_id}` | `{resources: [{sys_resource_code, qty}]}` | `200` `Plan` atualizado | `422` `{"resources.<código>": "BELOW_USAGE"}`; `404` plano não é da conta |
| P4 | `PATCH /account/organizations/{account_sys_id}` | `{organization_name}` | `204` | `422` `{organization_name: "REQUIRED"}`; `404` |
| P5 | `GET /account/invoices` | — | `200` lista de `Invoice` | — |
| P6 | `GET /account/contractor` | — | `200` `Contractor` | `404` a conta ainda não tem contratante (não é erro: o front mostra o formulário vazio) |
| P7 | `PUT /account/contractor` | `Contractor` | `200` `Contractor` salvo | `422` com a chave do campo: `REQUIRED` ou `INVALID` |

- **P1 Planos.** Um item por organização contratada pela conta, com o plano vigente (`account_sys_plan` com `ended_at` nulo, B6) e os recursos dele. O `qty_used` vem do uso real: pessoas ativas na organização por tipo de perfil e, no armazenamento, o espaço dos anexos em TB. Quando há uma redução agendada, vem em `pending_change`.
- **P2 Preços.** O preço mensal de **uma unidade** de cada recurso **para aquela organização**, porque o preço depende da região e da vertical dela (`sys_resource_price` com o `region_code` e o `vertical_code` do `account_sys`), mais as faixas de desconto por volume (`sys_volume_discount`). O front calcula o valor do plano novo enquanto a pessoa mexe no "−" e no "+" (fórmula abaixo).
- **P3 Alterar plano.** Recebe a quantidade nova de cada recurso; recurso ausente mantém o que está. Nenhuma quantidade pode ficar abaixo do uso arredondado para cima (`ceil(qty_used)`); se ficar, devolve `422` com a chave `resources.<código do recurso>`. O back recalcula o valor com a P2.
    - Se o plano ficou **mais caro**, o plano novo vale na hora: o vigente ganha `ended_at`, nasce um `account_sys_plan` novo com o mesmo `next_due_date`, e uma fatura à parte com `is_upgrade: true` cobra a diferença proporcional até o próximo vencimento (fórmula abaixo, a mesma que o front mostra no aviso "Atenção!").
    - Se ficou **mais barato**, a redução fica agendada para o `next_due_date` em `account_sys_new_plan` e volta em `pending_change`; não há cobrança nem estorno (ver Decisões em aberto).
    - Em todos os casos, cria a notificação "Plano alterado".
- **P4 Renomear organização.** O lápis do card em Minha conta. Grava `account_sys.organization_name`, e o nome novo vale em todo lugar: Home (C1), planos e faturas novas.
- **P5 Faturas.** Todas as faturas da conta, **mais recente primeiro** (`due_date`). A busca e o filtro por status são feitos no front. O back devolve `OVERDUE` quando a fatura está em aberto e o vencimento já passou. `payment_code` é a linha digitável do boleto (ou o Pix copia e cola), que o "Pagar" mostra para copiar (B5).
- **P7 Contratante.** Os dados que vão nas faturas (`account_data`). `gov_code` chega **só com dígitos**: 11 (CPF, `PERSON`) ou 14 (CNPJ, `LEGAL_ENTITY`); outro tamanho é `422` `{gov_code: "INVALID"}`. O e-mail de cobrança é o `responsible_email` (ver Decisões em aberto).

**Valor do plano** (P2 e P3). Para cada recurso, a faixa de desconto é a de `sys_volume_discount` em que a quantidade cai (`from ≤ qty ≤ to`); sem faixa, o desconto é zero. O valor de cada recurso é arredondado para o centavo mais próximo antes de somar.

```
value_cents = Σ round( qty × price_cents × (1 − discount_percent / 100) )
```

**Diferença proporcional ao subir o plano** (P3). O ciclo vai do mesmo dia no mês anterior até `next_due_date`; os dias que faltam contam a partir de hoje, entre 0 e o total do ciclo. O resultado é arredondado para o centavo mais próximo, e é zero quando o plano não fica mais caro.

```
cobranca = round( (value_cents_novo - value_cents_atual) × dias_que_faltam / dias_do_ciclo )
```

Na fatura dessa diferença, o `period_start` é hoje, o `period_end` é a véspera do `next_due_date`, `is_upgrade` é `true` e o mock usa vencimento em 3 dias (prazo real a definir).

## Notificações

O sino da Home mostra a contagem das não lidas e abre a lista agrupada por dia. O servidor cria os avisos (`account_sys_notification`, com o aviso da conta de B4) e manda o título e o texto **prontos**; o front só exibe. Todas as rotas exigem sessão.

| # | Método e rota | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- |
| N1 | `GET /notifications` | — | `200` lista de `Notification`, mais recente primeiro | — |
| N2 | `PUT /notifications/{id}/read` | — | `204` (grava `open = true`) | `404` não é da conta |
| N3 | `POST /notifications/read-all` | — | `204` (marca todas da conta) | — |

- A contagem do sino é calculada no front, pelas que têm `open: false`. A coluna `user.new_notification` não é usada.
- N2 é chamada ao tocar no aviso; em seguida o front abre o `link`, quando houver.
- `title`, `text` e `link` saem do `payload_json` do aviso. O `link` é uma **rota do front**, relativa, não uma URL completa. As que existem hoje são `/invoices`, `/plan/<account_sys_id>` e `/change-plan/<account_sys_id>`.

Avisos que o protótipo usa (a lista final depende do PO):

| Gatilho | Título | `link` | Organização |
| --- | --- | --- | --- |
| Conta criada | Boas-vindas ao Solvinn | — | não (aviso da conta, B4) |
| Plano alterado (P3) | Plano alterado | faturas, se gerou cobrança; senão, o plano | sim |
| Fatura emitida e ainda em aberto | Fatura em aberto | faturas | sim (B5) |
| Pagamento confirmado | Fatura paga | faturas | sim (B5) |
| Recurso todo em uso (`qty_used` = `qty`) | Gestores no limite do plano (o nome do recurso varia) | o plano | sim |
| Convidado aceitou o convite (A7) | Convite aceito | — | sim |

## Modelos

Nestas tabelas, "Obrig." sim quer dizer que o campo nunca vem `null` nem ausente. Os tipos são os do JSON: `string`, `int` (inteiro), `number` (aceita fração), `boolean`, `date` (`YYYY-MM-DD`) e `datetime` (ISO 8601 com fuso). A coluna "No banco" diz de onde vem cada campo (`tabela.coluna`); "B1" a "B6" são as mudanças da revisão do banco.

### Enums

| Enum | Valores | No banco | Se vier um valor desconhecido |
| --- | --- | --- | --- |
| `profile_type` | `MANAGER`, `SERVICE_DESK`, `SERVICE_PROVIDER` | `user_profile_type_enum` | é erro |
| `sys_resource_code` | `MANAGER`, `SERVICE_DESK`, `SERVICE_PROVIDER`, `STORAGE` (sugestão; o catálogo `sys_resource` ainda está vazio) | `sys_resource.code` | o front mostra o recurso pela `description`, sem ícone próprio |
| `invoice_status` | `PAYABLE`, `PAID`, `OVERDUE`, `REFUNDED`, `CANCELED` | `invoice_status_enum` | vira `PAYABLE` |
| `contractor_type` | `LEGAL_ENTITY`, `PERSON` | `contractor_type_enum` | vira `LEGAL_ENTITY` |

Os nomes exibidos dos perfis vêm de `profile_description` (e, no sistema, do vocabulário da organização), nunca do enum.

### Session (A1, A7, C5)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `access_token` | string | sim | — | vai no header `Authorization: Bearer` |
| `refresh_token` | string | sim | — | guardado pelo front; ver Decisões em aberto |
| `user` | `User` | sim | `user` | — |
| `membership` | `Membership` | não | `account_sys_user` | `null` no login (A1); preenchido em A7 e C5 |

### User (A2, C2, C3)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `user.id` | — |
| `first_name` | string | sim | `user.first_name` | — |
| `last_name` | string | sim | `user.last_name` | — |
| `email` | string | sim | `user.email` | o login; em minúsculas |
| `photo_url` | string | não | `user.photo_path` | URL montada pelo back a partir do caminho |

### Membership (A7, C5)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys_user.account_sys_id` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | — |
| `sys_name` | string | sim | `sys.name` | ex.: `"Solvinn"` |
| `profile_type` | `profile_type` | sim | `account_sys_user_profile.type` | — |
| `profile_description` | string | sim | `account_sys_user_profile.description` | nome do perfil, ex.: `"Atendente"` |
| `permissions` | string[] | sim | `sys_permission.code` (coluna nova sugerida) | códigos das permissões do perfil; `[]` se nenhuma |

### Invite (A6)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `token` | string | sim | `invite_code` (B2) | o mesmo da URL |
| `email` | string | sim | `invite_code.email` | — |
| `first_name` | string | sim | `user.first_name` | de quem foi convidado |
| `last_name` | string | sim | `user.last_name` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | via `account_sys_user_id` (B2) |
| `sys_name` | string | sim | `sys.name` | — |
| `profile_type` | `profile_type` | sim | `account_sys_user_profile.type` | — |
| `profile_description` | string | sim | `account_sys_user_profile.description` | — |
| `invited_by_name` | string | sim | `account_sys_user.invited_by` → `user` | nome completo de quem convidou (`invited_by` como `uuid`, ver melhorias da revisão) |
| `expires_at` | datetime | sim | `invite_code.expires_at` | — |

### AccountOrganization (C1)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `account_sys.id` | é o `account_sys_id` das outras rotas |
| `organization_name` | string | sim | `account_sys.organization_name` | nome atual |
| `sys_name` | string | sim | `sys.name` | o card mostra de qual sistema é |
| `profile_description` | string | sim | `account_sys_user_profile.description` | o perfil da pessoa ali |

### Plan (P1, P3), PlanResource e PendingChange

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys_plan.account_sys_id` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | — |
| `value_cents` | int | sim | `account_sys_plan.value` | em centavos (B3) |
| `subscribed_at` | datetime | sim | `account_sys_plan.subscribed_at` | — |
| `next_due_date` | date | sim | `account_sys_plan.next_due_date` | — |
| `resources` | `PlanResource[]` | sim | `account_sys_plan_resource` | um por recurso contratado |
| `resources[].sys_resource_code` | `sys_resource_code` | sim | `account_sys_plan_resource.sys_resource_code` | — |
| `resources[].description` | string | sim | `sys_resource.description` | nome do recurso para exibir, ex.: `"Gestores"` |
| `resources[].qty` | int | sim | `account_sys_plan_resource.qty` | contratado (armazenamento em TB) |
| `resources[].qty_used` | number | sim | `account_sys_plan_resource.exact_qty_used` | em uso; pode ter fração (armazenamento, ex.: `0.4`) |
| `pending_change` | `PendingChange` | não | `account_sys_new_plan` | redução agendada; `null` se não houver |
| `pending_change.value_cents` | int | sim | `account_sys_new_plan.value` | valor a partir de `starts_on` |
| `pending_change.starts_on` | date | sim | `account_sys_plan.next_due_date` | quando a redução vale |
| `pending_change.resources` | `{sys_resource_code, qty}[]` | sim | `account_sys_new_plan_resource` | as quantidades novas |

### PriceTable (P2)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys.id` | — |
| `resources` | `ResourcePrice[]` | sim | `sys_resource_price` | um por recurso do sistema |
| `resources[].sys_resource_code` | `sys_resource_code` | sim | `sys_resource_price.sys_resource_code` | — |
| `resources[].description` | string | sim | `sys_resource.description` | — |
| `resources[].price_cents` | int | sim | `sys_resource_price.price` | uma unidade por mês, na região e vertical da organização (B3) |
| `resources[].volume_discounts` | `{from, to, discount_percent}[]` | sim | `sys_volume_discount` | `[]` se não houver; `discount_percent` é `number` (ex.: `10` = 10%) |

Os preços do mock são exemplos (gestores R$ 89,90, atendentes R$ 59,90, prestadores R$ 29,90, armazenamento R$ 149,90 por TB); os reais dependem do PO.

### Invoice (P5)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `account_invoice.id` | — |
| `account_sys_id` | string | não | `account_invoice.account_sys_id` (B5) | — |
| `organization_name` | string | sim | `account_sys.organization_name` (B5) | — |
| `period_start` | date | sim | `account_invoice.period_start` | início do período cobrado |
| `period_end` | date | sim | `account_invoice.period_end` | fim do período cobrado |
| `is_upgrade` | boolean | sim | `account_invoice.is_upgrade` | `true` na cobrança da diferença de uma troca |
| `value_cents` | int | sim | `account_invoice.value` | em centavos (B3) |
| `due_date` | date | sim | `account_invoice.due_date` | — |
| `status` | `invoice_status` | sim | `account_invoice.status` | — |
| `payment_code` | string | não | `account_invoice.payment_code` (B5) | linha digitável ou Pix; preencher sempre em `PAYABLE` e `OVERDUE`: o Pagar mostra e copia |
| `paid_at` | datetime | não | `account_invoice.paid_at` (B5) | — |
| `file_url` | string | não | `account_invoice.file_path` | PDF da fatura |

### Contractor (P6, P7)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `contractor_type` | `contractor_type` | sim | `account_data.contractor_type` | — |
| `gov_name` | string | sim | `account_data.gov_name` | razão social, ou o nome da pessoa |
| `gov_code` | string | sim | `account_data.gov_code` | só dígitos: 11 (CPF) ou 14 (CNPJ) |
| `zip_code` | string | não | `account_data.zip_code` | só dígitos |
| `street` | string | não | `account_data.street` | — |
| `number` | string | não | `account_data.number` | — |
| `complement` | string | não | `account_data.complement` | — |
| `neighborhood` | string | não | `account_data.neighborhood` | — |
| `city` | string | não | `account_data.city` | — |
| `state` | string | não | `account_data.state` | sigla, ex.: `"SP"` |
| `country` | string | sim | `account_data.country` | ISO 3166, ex.: `"BR"` |
| `responsible_first_name` | string | não | `account_data.responsible_first_name` | — |
| `responsible_last_name` | string | não | `account_data.responsible_last_name` | — |
| `responsible_phone` | string | não | `account_data.responsible_phone` | só dígitos com DDD |
| `responsible_email` | string | sim | `account_data.responsible_email` | para onde vai a fatura; obrigatório na API, embora a coluna aceite nulo |

### Notification (N1)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `account_sys_notification.id` | — |
| `account_sys_id` | string | não | `account_sys_notification.account_sys_id` | `null` nos avisos da conta (B4) |
| `title` | string | sim | `payload_json.title` | pronto para exibir |
| `text` | string | não | `payload_json.text` | pronto para exibir; padrão `""` |
| `link` | string | não | `payload_json.link` | rota do front, ex.: `/invoices` |
| `created_at` | datetime | sim | `account_sys_notification.created_at` | agrupa a lista por dia |
| `open` | boolean | sim | `account_sys_notification.open` | `true` depois de lida |

## Decisões em aberto

Cada item tem um padrão para o back seguir enquanto a decisão não sai. Se o back escolher outro caminho, o front precisa ser avisado antes.

| Tema | Situação hoje | Padrão sugerido | Quem decide |
| --- | --- | --- | --- |
| Renovar o token | O front guarda o `refresh_token` e já sabe renovar ao tomar `401`, mas não há rota para isso | `POST /auth/refresh` com `{refresh_token}`, devolvendo `Session` (com o mesmo `membership`, se houver); refresh inválido dá `401` | back + front |
| Reduzir o plano | O app aplica na hora; o banco tem `account_sys_new_plan`, para agendar | a redução vale no `next_due_date`; o aumento vale na hora | PO |
| Desconto por volume | `sys_volume_discount` tem faixas, sem dizer como se aplicam | a faixa em que a quantidade cai vale para a quantidade toda | PO |
| Perfis × papéis do Solvinn | O banco tem 3 tipos de perfil; o Solvinn tem relator, atendente, apoio, escalonado, supervisor e administrador | o sistema resolve o papel a partir do perfil e das permissões, no contrato do sistema | PO |
| Convite para quem já tem conta | A7 pede senha | quem já tem conta não recebe link de senha: a organização aparece na Home dela, e o e-mail diz para entrar | PO |
| E-mail de cobrança | O banco não tem coluna própria | usar o `responsible_email` | PO |
| Mesmo CNPJ em duas contas | `gov_code` é único | manter único | PO |
| E-mail sem conta no login | A11 devolve `404` e o front avisa "Não há conta com este e-mail" | manter: o cadastro (A8) já revela quem tem conta | PO |
| Validade dos links e códigos | Sem prazo definido | código do login: 10 min e até 5 tentativas; nova senha: 1 h; código do cadastro: 15 min e até 5 tentativas; convite: 7 dias | PO |
| Limite de envios | Sem limite | até 3 e-mails de código (login ou cadastro) ou de nova senha por e-mail a cada 15 min, depois `429` | back |
| Preços, recursos e pagamento | Catálogo vazio; o "Pagar" só mostra a linha digitável | boleto com linha digitável; gateway, códigos dos recursos e preços reais a definir | PO |
| Prazo da fatura da diferença | 3 dias no mock | 3 dias | PO |
| Lista de notificações | Os 6 avisos do protótipo | começar por eles | PO |
| Paginação | Faturas e notificações vêm completas | sem paginação nesta versão; notificações dos últimos 90 dias | back + front |

## Fora deste contrato

- Push e e-mail das notificações: aqui o aviso fica só no sino.
- As rotas do sistema (ocorrências, fila, painel, relatórios, cadastro, configuração e a disponibilidade da atendente) vão num contrato separado.

## Checklist de entrega

- [ ] Banco com as mudanças B1 a B6 da revisão
- [ ] CORS liberado para a origem do front web (em desenvolvimento, `http://localhost:5310`), com o header `Authorization`
- [ ] Envelope de erro e status HTTP exatamente como em Convenções
- [ ] A1 a A12, com os e-mails do código do login, do código do cadastro, de nova senha e de convite
- [ ] C1 a C5
- [ ] P1 a P7, com o valor do plano e a diferença proporcional
- [ ] N1 a N3, com os avisos criados pelo servidor
- [ ] Regra de senha forte validada no back
- [ ] Um ambiente com dados de teste (uma conta contratante com plano e faturas, uma conta sem organização e um convite pendente), para ligar o front com `USE_MOCK=false`

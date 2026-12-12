# Solvinn · Contrato da API do Ecosys (para o back-end)

**Fonte oficial: este repositório** (`ecosys/contrato-api-ecosys.md` e `ecosys/openapi.yaml`), importado em 12/12/2026 da cópia de 11/12/2026. A cópia no Drive e a versão no Claude (https://claude.ai/artifact/8ZNgiAXf7Mgf5b6haNJ32R) deixam de ser a fonte. Mudou o contrato? Abra um PR aqui alterando os dois arquivos e o `CHANGELOG.md`.

## Objetivo

O back-end precisa entregar **29 endpoints REST em JSON** para o Ecosys funcionar sem mudar o front. O Ecosys cobre a área da conta: acesso, Home, Meus dados, Minha conta (plano e faturas) e notificações. Os campos e o fluxo foram aprovados pelo PO; o layout ainda muda, mas isso não afeta este contrato. Só a fatura digital (P8 e P9) ainda não está no front.

O front em Flutter já fala com esta API. Hoje ele roda com dados fake (`USE_MOCK=true`) e, para trocar pela API real, basta `USE_MOCK=false` e `API_URL` no `.env`. Por isso, **nomes de campo, tipos, formatos, rotas e status HTTP deste documento são o contrato**: se o back mudar algo, o front quebra na leitura.

**Os nomes seguem o banco.** Os campos do JSON têm os nomes das colunas do schema `ecosys` no Supabase, e cada modelo diz de qual tabela e coluna vem cada campo. A revisão do banco já está aplicada: o schema `ecosys` no Supabase tem 34 tabelas na leitura de 10/12/2026.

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
| Dinheiro | inteiro em **centavos**, campo terminado em `_cents` (R$ 89,90 = `8990`). Nunca decimal. O banco também guarda em centavos (`bigint`) |
| Enums | `string` em **maiúsculas**, iguais aos enums do banco (ex.: `PAYABLE`, `SERVICE_DESK`) |
| Códigos de validação | em `validationErrors`, também em maiúsculas: `REQUIRED`, `INVALID`, `WEAK`, `INCORRECT`, `BELOW_USAGE`, `DECLINED` |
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
  CV["Convite por e-mail<br/>A6, só para quem não tem conta"] -- "abre com o e-mail" --> CC
  CC["Criar conta<br/>A8, A9 e A10, ou A7 pelo convite"] -- conta criada --> EN["Entrar<br/>A11, A12 e A1, em 3 passos"]
  ES["Esqueci a senha<br/>A4, link por e-mail"] -- link no e-mail --> NS["Nova senha<br/>A5, token de uso único"]
  NS -- senha trocada --> EN
  EN -- sempre cai na Home --> HO["Home da conta (C1)<br/>Meus dados · Minha conta · Notificações"]
  HO -- "Entre por aqui! (C5)" --> SI["Sistema da organização<br/>fora deste contrato"]
```

O convite leva a criar a conta; quem já tem conta não recebe convite, só um e-mail avisando que entrou na organização, que leva ao login. O login não oferece criar conta. Criar conta e nova senha terminam no login, sem abrir sessão. O login sempre leva à Home da conta, e de lá "Entre por aqui!" (C5) leva ao sistema.

## Autenticação e acesso

O login tem **3 passos**, como no protótipo do PO: o e-mail, o código de 6 dígitos enviado para o e-mail e a senha. O telefone é só dado de contato. Os modelos `Session`, `User`, `Membership` e `Invite` estão em Modelos. Tabelas: `ecosys_user`, `pin_code`, `password_reset`, `invite_code` e `user_session`.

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
| A7 | `POST /invites/{token}/accept` | não | `{first_name, last_name, password}` | `204` | `404` convite inválido ou já usado; `409` o e-mail já tem conta; `422` `{first_name: "REQUIRED"}`, `{last_name: "REQUIRED"}` ou `{password: "WEAK"}` |
| A8 | `POST /auth/register/code` | não | `{first_name, last_name, email}` | `204` | `404` e-mail sem convite; `409` e-mail já cadastrado |
| A9 | `POST /auth/register/verify` | não | `{email, code}` | `204` | `422` `{code: "INVALID"}` |
| A10 | `POST /auth/register` | não | `{first_name, last_name, email, code, password}` | `204` | `404` e-mail sem convite; `409` e-mail já cadastrado; `422` `{code: "INVALID"}` ou `{password: "WEAK"}` |

**Regras de cada um:**

- **Quem tem conta.** É o e-mail com um `ecosys_user` que já tem senha (`password_hash` preenchido). O convidado que ainda não criou a conta tem `ecosys_user` sem senha (e sem nome) e conta como **sem conta** em todas as rotas (A11, A4, A7, A8 e A10).
- **Códigos de 6 dígitos** (A11 e A8). Ficam em `pin_code`, só o hash (`code_hash`), com `purpose` `LOGIN` ou `REGISTER`. Pedir de novo grava `invalidated_at` no anterior; cada código errado soma 1 em `attempts`, e passar do limite invalida o código.
- **A11, A12 e A1 Entrar, em 3 passos.** A11 manda um código de **6 dígitos** para o e-mail; e-mail sem conta devolve `404`, e o front avisa que não há conta com o e-mail. O login não oferece criar conta: a conta é criada na tela de cadastro do Ecosys, aberta pelo link do convite. Pedir de novo (o front libera o "Reenviar código" a cada 60 s) invalida o código anterior. A12 confere o código sem gastá-lo. A1 confere o código de novo e a senha: senha errada é `401` e **não gasta** o código, para a pessoa tentar de novo; o sucesso gasta o código (`used_at`), abre uma `user_session` sem organização (`account_sys_id` nulo, só o hash do refresh token) e devolve o `access_token`, o `refresh_token` e o usuário, sem `membership`. Código vencido ou já usado no A1 é `422` com a chave `code`, e o front volta para o passo do código. O front pede `GET /auth/me` ao reabrir o app para saber se a sessão continua valendo.
- **A3 Sair.** Grava `revoked_at` na `user_session` do token; o front apaga os tokens de qualquer jeito.
- **A4 Esqueci a senha.** Responde `204` **exista ou não** a conta, para não revelar quais e-mails estão cadastrados. Só quem tem conta recebe o e-mail, com o link `<URL do front>/set-new-password/<token>`, guardado em `password_reset` (só o `token_hash`). O token vale **uma vez** e precisa expirar (sugestão: 1 hora); pedir de novo grava `invalidated_at` no anterior.
- **A5 Nova senha.** Grava a senha (`password_hash` e `password_changed_at`) da pessoa dona do token, marca `used_at` e encerra as sessões abertas dela (`revoked_at`). Não abre sessão: o front manda a pessoa para o login.
- **A6 e A7 Convite.** Só recebe convite quem **ainda não tem conta**. O link leva à tela de cadastro do Ecosys, com a pessoa já incluída numa organização. Há dois convites, com e-mails diferentes: o do **dono** da conta que contratou a organização (`account_owner`, posto à mão pela nossa equipe) pede para ele se cadastrar; o de um **usuário**, que o administrador manda pelo sistema com o e-mail e o perfil, pede para se cadastrar e diz em qual organização a pessoa foi incluída. Nos dois, o back cria o `ecosys_user` só com o e-mail (sem nome e sem senha), o `account_sys_user` com o perfil e o `invite_code` ligado a ele (`account_sys_user_id`, só o `token_hash`), e manda o link `<URL do front>/invite/<token>`. A6 mostra de qual organização é o convite e se é do dono (`is_owner`), para a tela trazer o texto certo. O convite **leva a criar a conta**: o front abre a tela Criar conta com o e-mail fixo e o nome e o sobrenome em branco, para a pessoa preencher. Como o link já confirmou o e-mail, não há código: A7 recebe o nome, o sobrenome e a senha, completa o `ecosys_user` e consome o convite (`used_at`), junto com os outros convites pendentes do mesmo e-mail; a pessoa já está em cada organização pelo `account_sys_user`. Convite com `revoked_at`, vencido ou já usado é `404`. Não abre sessão: o front leva ao login, e as organizações já aparecem na Home. O banco ainda exige o nome (`first_name` e `last_name` `NOT NULL`): até a revisão aceitar nulo no convidado, o back grava `''` (o A6 não devolve esses campos).
- **Incluir quem já tem conta.** Quem já tem conta não recebe convite nem link de cadastro: o back cria o `account_sys_user` na hora e manda só um e-mail avisando que a pessoa foi incluída na organização, com um botão que abre `<URL do front>/home` (sem sessão, o front leva ao login). O aviso também fica no sino (ver Notificações).
- **A8 a A10 Criar conta, em 3 passos.** A8 manda um código de **6 dígitos** para o e-mail. A9 confere o código sem gastá-lo. A10 confere o código de novo, gasta o código e **não cria** o `ecosys_user`: só completa, com o nome, o sobrenome e a senha, o que o convite (A6) já criou, e os convites pendentes do e-mail valem como aceitos (`used_at`). Toda pessoa nasce de um convite, então e-mail sem `ecosys_user` é `404` em A8 e A10. Não abre sessão: depois do cadastro, o front leva ao login, e a pessoa já está na organização do convite.

**Senha forte** (A5, A7, A10 e C4). O back precisa validar a mesma regra do front: no mínimo **8 caracteres**, com **1 maiúscula, 1 minúscula, 1 número e 1 especial entre `@ # % & !`**, sem espaços. Regex usada no front: `^(?=.*[A-Z])(?=.*[a-z])(?=.*\d)(?=.*[@#%&!])(?!.*\s).{8,}$`. Senha fora da regra: `422` com `{"password": "WEAK"}` (no C4, a chave é `new_password`).

Exemplo da resposta de C5 (no A1, `membership` vem `null`):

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
    "is_admin": true,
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
| C5 | `POST /auth/organizations/{account_sys_id}/enter` | — | `200` `Session` com `membership` | `403` a pessoa não está na organização, ou o perfil dela está inativo (`is_enabled` = `false`) |

- **C1 Organizações da conta.** **Todas** as linhas de `account_sys_user` da pessoa, com o `account_sys` e o `sys` de cada uma, inclusive as com `is_enabled` = `false`: a pessoa vê o card de toda organização de que faz parte. O card inativo aparece marcado, e ao tocar nele o front avisa que o perfil está inativo e não chama o C5. Lista vazia `[]` para a conta criada pelo cadastro. O nome é o atual: se o dono renomear a organização em Minha conta, a Home mostra o nome novo.
- **C2 Nome.** Nome e sobrenome separados, como no formulário e no banco. Os dois são obrigatórios (`NOT NULL` no `ecosys_user`).
- **C3 E-mail.** O e-mail é o login. Devolve `409` se outra conta já usa o endereço; o próprio e-mail atual não é conflito. Não há confirmação por código nesta versão.
- **C4 Senha.** Senha atual errada é `422` com a chave `current_password`, **nunca `401`**. A nova segue a regra de senha forte; grava `password_changed_at`.
- **C5 Entrar na organização.** O "Entre por aqui!" do card. Abre uma `user_session` com o `account_sys_id` e devolve tokens válidos só para aquela organização, e o `membership` com o perfil e as permissões. Marca `first_access_at` no primeiro acesso. Perfil inativo (`is_enabled` = `false`) é `403`, mesmo que o front já tenha bloqueado. As rotas do sistema (fora deste contrato) usam esse token.

A disponibilidade da atendente (`disponivel`, `pausa`, `offline`) saiu deste contrato: é do sistema, não do Ecosys, e vai no contrato do sistema.

## Assinatura: Minha conta, plano e faturas

A assinatura pertence à **conta que contratou** (`account`), não à organização: uma conta pode contratar várias organizações (`account_sys`), e cada uma tem o seu plano. A conta tem **um dono**, a pessoa em `account_owner` (uma por conta), e só ela vê estas rotas. O dono é sempre mantido à mão pela nossa equipe, direto no banco: nenhuma rota cria nem troca o dono. Quem não contratou nada recebe listas vazias e `404` no contratante, e o front mostra a tela vazia. Todas as rotas exigem sessão e só enxergam o que é da conta do token.

| # | Método e rota | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- |
| P1 | `GET /account/plans` | — | `200` lista de `Plan` | — |
| P2 | `GET /account/plans/{account_sys_id}/prices` | — | `200` `PlanPrices` | `404` plano não é da conta |
| P3 | `PUT /account/plans/{account_sys_id}` | `{resources: [{sys_resource_code, qty}]}` | `200` `Plan` atualizado | `422` `{"resources.<código>": "BELOW_USAGE"}`; `404` plano não é da conta |
| P4 | `PATCH /account/organizations/{account_sys_id}` | `{organization_name}` | `204` | `422` `{organization_name: "REQUIRED"}`; `404` |
| P5 | `GET /account/invoices` | — | `200` lista de `Invoice` | — |
| P6 | `GET /account/contractor` | — | `200` `Contractor` | `404` a conta ainda não tem contratante (não é erro: o front mostra o formulário vazio) |
| P7 | `PUT /account/contractor` | `Contractor` | `200` `Contractor` salvo | `422` com a chave do campo: `REQUIRED` ou `INVALID` |
| P8 | `GET /account/invoices/{id}` | — | `200` `Invoice` | `404` a fatura não é da conta |
| P9 | `POST /account/invoices/{id}/credit-card` | `{card_token}` | `200` `Invoice` paga | `404` a fatura não é da conta; `409` a fatura não está em aberto; `422` `{card_token: "DECLINED"}` cartão recusado |

- **P1 Planos.** Um item por organização contratada pela conta, com o plano vigente (`account_sys_plan` com `ended_at` nulo) e os recursos dele. O `qty_used` é o uso real, que o back calcula e grava em `account_sys_plan_resource.qty_used`: pessoas ativas na organização por tipo de perfil e, no armazenamento, o espaço dos anexos em TB. Quando há uma redução agendada, vem em `pending_change`.
- **P2 Tabela de preços.** As faixas de quantidade de cada recurso do plano, com o preço unitário de cada faixa. O front pede uma vez ao abrir o Alterar plano e calcula o valor a cada "−" e "+" (fórmula abaixo), sem chamar o back a cada toque. **O desconto por volume é interno:** o back já aplica o desconto no preço unitário de cada faixa, e nem a API nem a tela mostram o percentual ou o valor do desconto; o front mostra só o total, já com o desconto. O preço depende da região e da vertical da organização (`sys_resource_price` com o `region_code` e o `vertical_code` do `account_sys`), com as faixas de `sys_volume_discount`.
- **P3 Alterar plano.** Recebe a quantidade nova de cada recurso; um recurso que não vier no corpo continua com a quantidade que já tem (o front manda todos). Nenhuma quantidade pode ficar abaixo do uso arredondado para cima (`ceil(qty_used)`); se ficar, devolve `422` com a chave `resources.<código do recurso>`. O back calcula de novo o valor e a diferença com a mesma conta do front (Valor do plano), sem confiar no que a tela mostrou.
    - Se o plano ficou **mais caro**, o plano novo vale na hora: o vigente ganha `ended_at`, nasce um `account_sys_plan` novo com o mesmo `next_due_date` (e o `qty_used` de cada recurso), uma redução que estava agendada é apagada, e uma fatura à parte (com o `account_sys_id`) com `is_upgrade: true` cobra a diferença proporcional até o próximo vencimento (fórmula abaixo; o front calcula o mesmo valor e mostra no aviso "Atenção!").
    - Se ficou **mais barato**, a redução fica agendada em `account_sys_new_plan`, com `starts_on` no `next_due_date`, e volta em `pending_change`. Há uma por organização: uma redução nova substitui a anterior; não há cobrança nem estorno (ver Decisões em aberto).
    - Em todos os casos, cria a notificação "Plano alterado".
- **P4 Renomear organização.** O lápis do card em Minha conta. Grava `account_sys.organization_name`, e o nome novo vale em todo lugar: Home (C1), planos e faturas novas.
- **P5 Faturas.** Todas as faturas da conta, **mais recente primeiro** (`due_date`). A busca e o filtro por status são feitos no front. O back devolve `OVERDUE` quando a fatura está em aberto e o vencimento já passou. O "Pagar" de uma fatura em aberto (`PAYABLE` ou `OVERDUE`) abre a **fatura digital** (P8 e P9). Quando o gateway confirma, o back grava `paid_at` e `payment_method` juntos (`PIX`, `BANK_SLIP` ou `CREDIT_CARD`); no estorno, `refunded_at`.
- **P8 e P9 Fatura digital.** A tela que o "Pagar" abre, na rota do front `/invoices/<id>`, que também serve de `link` de aviso e de e-mail. P8 traz a fatura com o que o gateway gerou para ela (`account_invoice_gateway`), e a pessoa escolhe como pagar entre os três métodos:
    - **Pix:** o QR code (`gateway_qrcode_pix_encoded_image`) e o copia e cola (`gateway_qrcode_pix_payload`).
    - **Boleto:** a linha digitável (`gateway_bank_slip_identification_field`) e o código de barras (`gateway_bank_slip_code`), para copiar.
    - **Cartão de crédito:** o front manda os dados do cartão direto ao gateway, pelo SDK dele, e recebe um token de uso único; os dados do cartão nunca passam pelo back nem ficam guardados. P9 recebe o token e cobra no gateway na hora: aprovado, grava `paid_at` e `payment_method` `CREDIT_CARD`, devolve a fatura `PAID` e cria o aviso "Fatura paga"; recusado, é `422` `{card_token: "DECLINED"}`, e a pessoa pode tentar outro cartão ou outro método.
    - Pix e boleto se confirmam depois, pelo retorno do gateway (fora deste contrato), que grava o pagamento e cria o aviso "Fatura paga". Fatura paga, estornada ou cancelada abre só com a situação, sem os métodos.
- **P7 Contratante.** Os dados que vão nas faturas (`account_data`). `gov_code` chega **só com dígitos**: 11 (CPF, `PERSON`) ou 14 (CNPJ, `LEGAL_ENTITY`); outro tamanho é `422` `{gov_code: "INVALID"}`. A fatura vai para `sending_invoices_email`, e as notas fiscais para `sending_tax_documents_email`; o `responsible_email` é só o contato do responsável.

**Valor do plano** (Alterar plano e P3). O back monta as faixas da P2 a partir de `sys_volume_discount` (`qty_from ≤ qty ≤ qty_to`; `qty_to` nulo é sem teto): em cada faixa, o preço unitário é o `price_cents` com o desconto, arredondado para o centavo mais próximo; entre as faixas de desconto e antes da primeira, vale o preço cheio. Assim as faixas começam em 0 e vão sem buracos até a última, sem teto. A faixa vale para a quantidade toda, **sem escalonamento** (decisão do PO). O front (no Alterar plano) e o back (na P3) fazem a mesma conta:

```
unit_price_cents = round( price_cents × (1 − discount_percent / 100) )   na P2, por faixa
value_cents = Σ qty × unit_price_cents                                    com a faixa em que qty cai
```

**Diferença proporcional ao subir o plano** (Alterar plano e P3). O ciclo vai do mesmo dia no mês anterior até `next_due_date`; os dias que faltam contam a partir de hoje, entre 0 e o total do ciclo. O resultado é arredondado para o centavo mais próximo, e é zero quando o plano não fica mais caro.

```
cobranca = round( (value_cents_novo - value_cents_atual) × dias_que_faltam / dias_do_ciclo )
```

O front calcula esse valor para o aviso "Atenção!", e a P3 cobra o que o back calcular. Na fatura dessa diferença, o `period_start` é hoje, o `period_end` é a véspera do `next_due_date`, `is_upgrade` é `true` e o mock usa vencimento em 3 dias (prazo real a definir).

## Notificações

O sino da Home mostra a contagem das não lidas e abre a lista agrupada por dia; o aviso também pode chegar por e-mail. O servidor cria os avisos (`notification`, com o detalhe em `account_notification`, aviso da conta, ou em `account_sys_notification`, aviso de uma organização) e manda o título e o texto **prontos**; o front só exibe. Todas as rotas exigem sessão.

| # | Método e rota | Corpo | Sucesso | Erros |
| --- | --- | --- | --- | --- |
| N1 | `GET /notifications` | — | `200` lista de `Notification`, mais recente primeiro | — |
| N2 | `PUT /notifications/{id}/read` | — | `204` (grava `open = true`) | `404` não é da conta |
| N3 | `POST /notifications/read-all` | — | `204` (marca todas da conta) | — |

- **E-mail do aviso.** Vai quando o tipo da ação manda (`sys_action_type.by_email`), para a pessoa do aviso (`notification.ecosys_user_id`), uma vez, quando é criado: o back grava `email_sent_at` e só manda os que estão com ele nulo. O aviso da conta (`account_notification`) vai sempre e **só por e-mail**, nunca por push, com o conteúdo montado pelo back. O do aviso da organização sai de `email_payload_json`. O e-mail pode ser só informativo ou levar um link, já definido quando a mensagem é montada: não há link padrão. Quando leva, o botão abre `<URL do front><link>`. Ler o e-mail não marca o aviso como lido: isso só acontece no sino (N2 e N3).
- A contagem do sino é calculada no front, pelas que têm `open: false`.
- N2 é chamada ao tocar no aviso; em seguida o front abre o `link`, quando houver.
- `title`, `text` e `link` saem do `payload_json` do aviso. O `link` é uma **rota do front**, relativa, não uma URL completa. As que existem hoje são `/invoices`, `/invoices/<id>` (a fatura digital), `/plan/<account_sys_id>` e `/change-plan/<account_sys_id>`.

Avisos que o protótipo usa (a lista final depende do PO):

| Gatilho | Título | `link` | Organização |
| --- | --- | --- | --- |
| Conta criada | Boas-vindas ao Solvinn | — | não (`account_notification`) |
| Plano alterado (P3) | Plano alterado | faturas, se gerou cobrança; senão, o plano | sim |
| Fatura emitida e ainda em aberto | Fatura em aberto | faturas | sim |
| Pagamento confirmado | Fatura paga | faturas | sim |
| Recurso todo em uso (`qty_used` = `qty`) | Gestores no limite do plano (o nome do recurso varia) | o plano | sim |
| Convidado criou a conta pelo convite (A7) | Convite aceito | — | sim |
| Quem já tem conta foi incluído numa organização | Você entrou na organização (o nome varia) | — | sim |

## Regras do back sem rota

**Ledger de auditoria** (`account_sys_ledger`). Cada organização tem a sua corrente, em ordem de `seq` (começa em 1). O back grava um registro para cada ação cujo tipo tem `emits_ledger`, na mesma transação da ação, e ninguém altera nem apaga (gatilho `forbid_change()`).

| Campo | Valor |
| --- | --- |
| `hash_algorithm` | `SHA-256` |
| `previous_hash` | o `current_hash` do registro anterior da organização; no **primeiro registro** (`seq` = 1), **64 zeros** (`0000…0000`) |
| `current_hash` | SHA-256, em hexadecimal minúsculo (64 caracteres), do texto `previous_hash` + `seq` + `payload_json`, com o JSON em forma canônica (chaves em ordem alfabética, sem espaços) |

Para conferir a corrente, recalcule cada `current_hash` em ordem de `seq` e compare com o `previous_hash` do seguinte; uma diferença aponta o registro alterado.

## Modelos

Nestas tabelas, "Obrig." sim quer dizer que o campo nunca vem `null` nem ausente. Os tipos são os do JSON: `string`, `int` (inteiro), `number` (aceita fração), `boolean`, `date` (`YYYY-MM-DD`) e `datetime` (ISO 8601 com fuso). A coluna "No banco" diz de onde vem cada campo (`tabela.coluna`).

### Enums

| Enum | Valores | No banco | Se vier um valor desconhecido |
| --- | --- | --- | --- |
| `profile_type` | `MANAGER`, `SERVICE_DESK`, `SERVICE_PROVIDER` | `user_profile_type_enum` | é erro |
| `sys_resource_code` | os códigos do catálogo `sys_resource` (ainda vazio) | `sys_resource.code` | não é enum fechado: o front mostra o recurso pela `description` |
| `invoice_status` | `PAYABLE`, `PAID`, `OVERDUE`, `REFUNDED`, `CANCELED` | `invoice_status_enum` | vira `PAYABLE` |
| `contractor_type` | `LEGAL_ENTITY`, `PERSON` | `contractor_type_enum` | vira `LEGAL_ENTITY` |
| `payment_method` | `PIX`, `BANK_SLIP`, `CREDIT_CARD` | `payment_method_enum` | o front não mostra a forma |

Os nomes exibidos dos perfis vêm de `profile_description` (e, no sistema, do vocabulário da organização), nunca do enum. O sistema resolve o papel da pessoa a partir do perfil e das permissões, no contrato do sistema.

### Session (A1, C5)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `access_token` | string | sim | — | vai no header `Authorization: Bearer` |
| `refresh_token` | string | sim | `user_session.refresh_token_hash` | guardado pelo front; o banco guarda só o hash; ver Decisões em aberto |
| `user` | `User` | sim | `ecosys_user` | — |
| `membership` | `Membership` | não | `account_sys_user` | `null` no login (A1); preenchido em C5 |

### User (A2, C2, C3)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `ecosys_user.id` | — |
| `first_name` | string | sim | `ecosys_user.first_name` | — |
| `last_name` | string | sim | `ecosys_user.last_name` | — |
| `email` | string | sim | `ecosys_user.email` | o login; em minúsculas |
| `photo_url` | string | não | `ecosys_user.photo_path` | URL montada pelo back a partir do caminho |

### Membership (C5)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys_user.account_sys_id` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | — |
| `sys_name` | string | sim | `sys.name` | ex.: `"Solvinn"` |
| `profile_type` | `profile_type` | sim | `account_sys_user_profile.type` | — |
| `profile_description` | string | sim | `account_sys_user_profile.description` | nome do perfil, ex.: `"Atendente"` |
| `is_admin` | boolean | sim | `account_sys_user.is_admin` | administrador da organização: acesso total dentro dela, independentemente das `permissions` do perfil |
| `permissions` | string[] | sim | `account_sys_user_profile_sys_permission.sys_permission_code` | códigos das permissões do perfil; `[]` se nenhuma |

### Invite (A6)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `token` | string | sim | `invite_code.token_hash` | o mesmo da URL; o banco guarda só o hash |
| `email` | string | sim | `invite_code.email` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | via `invite_code.account_sys_user_id` |
| `sys_name` | string | sim | `sys.name` | — |
| `profile_type` | `profile_type` | sim | `account_sys_user_profile.type` | — |
| `profile_description` | string | sim | `account_sys_user_profile.description` | — |
| `invited_by_name` | string | sim | `account_sys_user.invited_by` | nome de quem convidou, guardado como estava na hora (retrato, não FK) |
| `expires_at` | datetime | sim | `invite_code.expires_at` | — |
| `is_owner` | boolean | sim | `account_owner` | `true` quando a pessoa é a dona da conta que contratou a organização: a tela de cadastro traz o texto do dono |

### AccountOrganization (C1)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `account_sys.id` | é o `account_sys_id` das outras rotas |
| `organization_name` | string | sim | `account_sys.organization_name` | nome atual |
| `sys_name` | string | sim | `sys.name` | o card mostra de qual sistema é |
| `is_enabled` | boolean | sim | `account_sys_user.is_enabled` | `false`: o card aparece marcado como inativo e não entra (C5) |

### Plan (P1, P3), PlanResource e PendingChange

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys_plan.account_sys_id` | — |
| `organization_name` | string | sim | `account_sys.organization_name` | — |
| `value_cents` | int | sim | `account_sys_plan.value_cents` | — |
| `subscribed_at` | datetime | sim | `account_sys_plan.subscribed_at` | — |
| `next_due_date` | date | sim | `account_sys_plan.next_due_date` | — |
| `resources` | `PlanResource[]` | sim | `account_sys_plan_resource` | um por recurso contratado |
| `resources[].sys_resource_code` | `sys_resource_code` | sim | `account_sys_plan_resource.sys_resource_code` | — |
| `resources[].description` | string | sim | `sys_resource.description` | nome do recurso para exibir, ex.: `"Gestores"` |
| `resources[].qty` | int | sim | `account_sys_plan_resource.qty` | contratado (armazenamento em TB) |
| `resources[].qty_used` | number | sim | `account_sys_plan_resource.qty_used` | em uso; pode ter fração (armazenamento, ex.: `0.4`) |
| `pending_change` | `PendingChange` | não | `account_sys_new_plan` | redução agendada; `null` se não houver |
| `pending_change.value_cents` | int | sim | `account_sys_new_plan.value_cents` | valor a partir de `starts_on` |
| `pending_change.starts_on` | date | sim | `account_sys_new_plan.starts_on` | quando a redução vale (o `next_due_date` do plano vigente) |
| `pending_change.resources` | `{sys_resource_code, qty}[]` | sim | `account_sys_new_plan_resource` | as quantidades novas |

### PlanPrices (P2)

Montado pelo back a partir de `sys_resource_price` e `sys_volume_discount`. Não traz o percentual nem o valor do desconto: só o preço unitário de cada faixa, já descontado.

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `account_sys_id` | string | sim | `account_sys.id` | — |
| `resources` | array | sim | — | um por recurso do plano |
| `resources[].sys_resource_code` | `sys_resource_code` | sim | `sys_resource_price.sys_resource_code` | — |
| `resources[].bands` | array | sim | — | as faixas, da menor quantidade para a maior, a partir de 0 e sem buracos |
| `resources[].bands[].qty_from` | int | sim | `sys_volume_discount.qty_from` | primeira quantidade da faixa (0 na primeira) |
| `resources[].bands[].qty_to` | int | não | `sys_volume_discount.qty_to` | última quantidade da faixa; nulo na última, sem teto |
| `resources[].bands[].unit_price_cents` | int | sim | — | preço de uma unidade nessa faixa, já com o desconto (fórmula em Valor do plano) |

Exemplo (atendentes com 5% de 20 a 49 e 10% a partir de 50):

```json
{
  "account_sys_id": "4f1c2a9e-...",
  "resources": [
    {
      "sys_resource_code": "SERVICE_DESK",
      "bands": [
        { "qty_from": 0, "qty_to": 19, "unit_price_cents": 5990 },
        { "qty_from": 20, "qty_to": 49, "unit_price_cents": 5691 },
        { "qty_from": 50, "qty_to": null, "unit_price_cents": 5391 }
      ]
    }
  ]
}
```

Os preços do mock são exemplos (gestores R$ 89,90, atendentes R$ 59,90, prestadores R$ 29,90, armazenamento R$ 149,90 por TB); os reais dependem do PO.

### Invoice (P5, P8 e P9)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `account_invoice.id` | — |
| `account_sys_id` | string | não | `account_invoice.account_sys_id` | — |
| `organization_name` | string | não | `account_sys.organization_name` | `null` quando a fatura não é de uma organização |
| `period_start` | date | sim | `account_invoice.period_start` | início do período cobrado |
| `period_end` | date | sim | `account_invoice.period_end` | fim do período cobrado |
| `is_upgrade` | boolean | sim | `account_invoice.is_upgrade` | `true` na cobrança da diferença de uma troca |
| `value_cents` | int | sim | `account_invoice.value_cents` | — |
| `due_date` | date | sim | `account_invoice.due_date` | — |
| `status` | `invoice_status` | sim | `account_invoice.status` | — |
| `gateway_qrcode_pix_payload` | string | não | `account_invoice_gateway.gateway_qrcode_pix_payload` | Pix copia e cola; a fatura digital mostra e copia |
| `gateway_qrcode_pix_encoded_image` | string | não | `account_invoice_gateway.gateway_qrcode_pix_encoded_image` | QR code do Pix em base64 |
| `gateway_bank_slip_identification_field` | string | não | `account_invoice_gateway.gateway_bank_slip_identification_field` | linha digitável do boleto; a fatura digital mostra e copia |
| `gateway_bank_slip_code` | string | não | `account_invoice_gateway.gateway_bank_slip_code` | código de barras do boleto |
| `paid_at` | datetime | não | `account_invoice.paid_at` | preenchido em `PAID` e em `REFUNDED` (o estorno mantém a data do pagamento) |
| `refunded_at` | datetime | não | `account_invoice.refunded_at` | preenchido só em `REFUNDED` |
| `payment_method` | `payment_method` | não | `account_invoice.payment_method` | como foi paga; preenchido junto com `paid_at` |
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
| `responsible_email` | string | não | `account_data.responsible_email` | contato do responsável |
| `sending_invoices_email` | string | sim | `account_data.sending_invoices_email` | para onde vai a fatura; obrigatório na API, embora a coluna aceite nulo |
| `sending_tax_documents_email` | string | não | `account_data.sending_tax_documents_email` | para onde vão as notas fiscais |

### Notification (N1)

| Campo | Tipo | Obrig. | No banco | Observação |
| --- | --- | --- | --- | --- |
| `id` | string | sim | `notification.id` | — |
| `account_sys_id` | string | não | `account_sys_notification.account_sys_id` | `null` nos avisos da conta (`account_notification`) |
| `title` | string | sim | `payload_json.title` | pronto para exibir |
| `text` | string | não | `payload_json.text` | pronto para exibir; padrão `""` |
| `link` | string | não | `payload_json.link` | rota do front, ex.: `/invoices` |
| `created_at` | datetime | sim | `notification.created_at` | agrupa a lista por dia |
| `open` | boolean | sim | `notification.open` | `true` depois de lida |

## Decisões em aberto

Cada item tem um padrão para o back seguir enquanto a decisão não sai. Se o back escolher outro caminho, o front precisa ser avisado antes.

| Tema | Situação hoje | Padrão sugerido | Quem decide |
| --- | --- | --- | --- |
| Renovar o token | O front guarda o `refresh_token` e já sabe renovar ao tomar `401`, mas não há rota para isso; o banco já tem `user_session` com `replaced_by` | `POST /auth/refresh` com `{refresh_token}`, devolvendo `Session` (com o mesmo `membership`, se houver) e um refresh novo (o antigo ganha `revoked_at` e `replaced_by`); refresh inválido dá `401` | back + front |
| Reduzir o plano | O app e o banco agendam a redução (`account_sys_new_plan.starts_on`, uma por organização) | a redução vale no `next_due_date`; o aumento vale na hora | PO |
| E-mail sem conta no login | A11 devolve `404` e o front avisa "Não há conta com este e-mail" | manter: o cadastro (A8) já revela quem tem conta | PO |
| Validade dos links e códigos | Sem prazo definido | código do login: 10 min e até 5 tentativas; nova senha: 1 h; código do cadastro: 15 min e até 5 tentativas; convite: 7 dias | PO |
| Limite de envios | Sem limite | até 3 e-mails de código (login ou cadastro) ou de nova senha por e-mail a cada 15 min, depois `429` | back |
| Preços e recursos | Catálogo vazio | códigos dos recursos e preços reais a definir | PO |
| Prazo da fatura da diferença | 3 dias no mock | 3 dias | PO |
| Gateway de pagamento | Não escolhido | um gateway com Pix, boleto e SDK que gera o token do cartão no navegador e no app; o front recebe a chave pública dele no `.env` | PO + back |
| Parcelamento no cartão | Sem definição | à vista, sem parcelas | PO |
| Lista de notificações | Os 6 avisos do protótipo | começar por eles | PO |
| Paginação | Faturas e notificações vêm completas | sem paginação nesta versão; notificações dos últimos 90 dias | back + front |

## Fora deste contrato

- Push dos avisos das organizações e o cadastro do aparelho: entram com o app nativo. O aviso da conta não vai por push. O banco já guarda os aparelhos (`user_device`) e a data do envio (`notification.push_notification_sent_at`).
- O retorno do gateway (webhook) que confirma o Pix e o boleto e avisa o estorno.
- As rotas do sistema (ocorrências, fila, painel, relatórios, cadastro, configuração e a disponibilidade da atendente) vão num contrato separado.

## Checklist de entrega

- [ ] CORS liberado para a origem do front web (em desenvolvimento, `http://localhost:5310`), com o header `Authorization`
- [ ] Envelope de erro e status HTTP exatamente como em Convenções
- [ ] A1 a A12, com os e-mails do código do login, do código do cadastro, de nova senha e de convite (um para o dono e outro para o usuário), e o e-mail de quem já tem conta e foi incluído numa organização
- [ ] C1 a C5
- [ ] P1 a P9, com a cobrança do cartão pelo token na P9, a tabela de preços (desconto por faixa já aplicado no preço unitário) e o valor e a diferença proporcional calculados de novo no back na P3
- [ ] N1 a N3, com os avisos criados pelo servidor e o e-mail de cada um (`by_email`, `email_sent_at`)
- [ ] Ledger de auditoria com o primeiro `previous_hash` de 64 zeros e SHA-256
- [ ] Regra de senha forte validada no back
- [ ] Um ambiente com dados de teste (uma conta contratante com plano e faturas, uma conta sem organização e um convite pendente), para ligar o front com `USE_MOCK=false`

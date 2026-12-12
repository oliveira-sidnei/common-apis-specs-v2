# Ecosys — histórico do contrato

## 2.0.0 — 12/12/2026

Revisão do PO (cópia de 11/12/2026). **Versão maior: quebra o front** — cadastro passa a ser só por convite, a fatura digital chega e vários modelos mudam de forma. Rotas do front: **29** (A1–A12, C1–C5, P1–P9, N1–N3), mais `/auth/refresh`, as duas internas de convite e o JWKS.

### Quebras (o front precisa mudar)

- **C2-01** "Quem tem conta" = `ecosys_user` **com senha**. O convidado sem senha conta como sem conta em tudo (A4, A7, A8, A10, A11).
- **C2-02** **Cadastro só por convite.** E-mail sem `ecosys_user` → `404` em A8 e A10; A10 completa a pessoa criada pelo convite (não cria) e dá os convites pendentes por aceitos.
- **C2-03** **A7 cria a conta** com `{first_name, last_name, password}`, sem código, e responde **`204` sem sessão** (antes devolvia `Session`); `409` se o e-mail já tem conta. O front leva ao login.
- **C2-04** Dois convites: do **dono** e do **usuário**. `Invite` perde `first_name`/`last_name`, ganha **`is_owner`**; `invited_by_name` vem do texto `invited_by` (retrato).
- **C2-05** Incluir quem já tem conta: vínculo na hora, e-mail com link `/home` e aviso "Você entrou na organização" — sem convite nem token.
- **C2-06** `C1` lista **todos** os vínculos, inclusive `is_enabled = false` (card marcado, não entra); `AccountOrganization` perde `profile_description`, ganha `is_enabled`.
- **C2-07** `C5` devolve `403` com vínculo inativo; `Membership` ganha **`is_admin`**.
- **C2-08** P2: `PriceTable` → **`PlanPrices`** com `resources[].bands[]` (`qty_from`, `qty_to` anulável, `unit_price_cents`) — o percentual do desconto não aparece mais na API.
- **C2-09** Valor do plano: `unit_price_cents` da faixa **arredondado antes** de multiplicar pela quantidade (front e back fazem a mesma conta).
- **C2-10** `resources[].qty_used` é `number` gravado pelo back; o plano novo copia o uso; a redução volta com `starts_on` (date).
- **C2-11** `Invoice`: sai `payment_code`; entram `gateway_qrcode_pix_payload`, `gateway_qrcode_pix_encoded_image`, `gateway_bank_slip_identification_field`, `gateway_bank_slip_code`, `refunded_at` e `payment_method` (`PIX`/`BANK_SLIP`/`CREDIT_CARD`); `organization_name` pode ser `null`.
- **C2-12** **Fatura digital:** `P8 GET /account/invoices/{id}` e `P9 POST /account/invoices/{id}/credit-card` `{card_token}` (`409` não está em aberto, `422 DECLINED`). O cartão vai direto ao gateway pelo SDK — nunca passa pelo back.
- **C2-13** `Contractor`: `responsible_email` opcional; **`sending_invoices_email` obrigatório**; `sending_tax_documents_email` opcional. Nenhuma rota cria conta nem dono.
- **C2-14** Aviso pode chegar por **e-mail** (tipos com `by_email`); o aviso da conta vai sempre e só por e-mail.
- **C2-15** Ledger: `current_hash = SHA-256(previous_hash + seq + json canônico)` — regra do back, sem rota nem mudança no front.
- **C2-16** `validationErrors` aceita **`DECLINED`**.

### Rotas novas

- **P8** `GET /account/invoices/{id}` → `200` `Invoice` (a fatura digital, com os dados do gateway), `404`.
- **P9** `POST /account/invoices/{id}/credit-card` `{card_token}` → `200` `Invoice` paga; `404`, `409` (não está em aberto), `422` `{card_token: "DECLINED"}`. O front manda o cartão direto ao gateway pelo SDK — os dados do cartão nunca passam pelo back.
- `POST /internal/accounts/{account_id}/owner-invite` `{email}` → `201`. **Interna, não é para o front** — a equipe chama depois de inserir a conta (autenticada por `X-Internal-Api-Key`).

### O que não mudou

`/auth/refresh` continua (padrão de "Decisões em aberto"). A11 continua `404` para e-mail sem conta.

## 1.0.0 — 09/12/2026

Primeira versão neste repositório. Ela é o contrato aprovado pelo PO (cópia de 08/12/2026), com o que o back precisou acrescentar ou corrigir ao implementar. **Nada aqui muda o comportamento que o front já espera**, mas o front precisa saber de três pontos, marcados ⚠️.

**Rotas do front (27):** A1 a A12, C1 a C5, P1 a P7 e N1 a N3, como no `contrato-api-ecosys.md`.

**Acrescentado pelo back:**

- ⚠️ `POST /auth/refresh` `{refresh_token}` → `Session`. É a rota de renovação que o contrato sugeria em "Decisões em aberto". Refresh inválido ou reusado → `401`. O front deve chamá-la ao tomar `401` numa rota 🔒 e, se ela também der `401`, mandar para o login.
- ⚠️ `PUT /account/contractor` (P7) pode responder `409` quando o CNPJ ou CPF já pertence a outra conta (decisão "Mesmo CNPJ em duas contas", padrão manter único).
- ⚠️ `429 TOO_MANY_REQUESTS` em A4, A8 e A11 quando passa de 3 e-mails por endereço em 15 min, com o envelope de erro de sempre.
- `POST /internal/organizations/{account_sys_id}/invites`: cria o convite. Interna, chamada pelo sistema da organização com o token da organização e a permissão `USERS`. **Não é para o front.**
- `GET /.well-known/jwks.json`: chave pública dos tokens, para o sistema da organização validar o token que C5 e A7 emitem. **Não é para o front.**

**Correções do OpenAPI** em relação à primeira geração, para bater com o contrato escrito:

- `Session.membership` e `Plan.pending_change` com `nullable` dentro do schema; o campo também declara `type: object` junto do `allOf`, exigido pelo OpenAPI 3.0 quando `nullable` aparece no mesmo nível (achado do `redocly lint`).
- `I1.expires_at` anulável (convite para quem já tem senha não tem link).
- `Contractor.gov_code` sem `pattern` no pedido: quem valida é o servidor (`422 INVALID`).

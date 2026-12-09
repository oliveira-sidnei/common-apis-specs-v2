# Ecosys — histórico do contrato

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

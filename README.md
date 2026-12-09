# common-api-specs

Contratos de API dos produtos da Ninho Ventures. Cada produto tem uma pasta com o contrato em formato máquina (OpenAPI) e o contrato explicado (Markdown). Front, back e os sistemas que integram leem daqui.

**Este repositório só guarda contratos.** Dumps de banco, SRS, análises e specs de implementação ficam no repositório de cada aplicação.

## Produtos

| Pasta | Produto | Versão atual | Consumidores | Documentação navegável |
| --- | --- | --- | --- | --- |
| [`ecosys/`](ecosys/) | Ecosys: área da conta (acesso, Home, Meus dados, assinatura, notificações) | 1.0.0 | front Flutter do Ecosys · `ecosys-back-end` · sistema Solvinn (rotas internas e JWKS) | GitHub Pages → `/ecosys/` |

## Estrutura de cada produto

```
<produto>/
├── openapi.yaml            contrato em formato máquina — fonte da verdade de rotas, campos, tipos e status
├── contrato-<produto>.md   contrato explicado: regras, fluxos, decisões em aberto
└── CHANGELOG.md            o que mudou em cada versão e se quebra os consumidores
```

`openapi.yaml` e o `.md` mudam juntos, no mesmo PR. Havendo divergência entre os dois, quem descobrir corrige no PR seguinte; até lá, vale o `.md`, que é o que o PO aprovou.

## Como mudar um contrato

```mermaid
flowchart LR
  A["Proposta<br/>issue ou PR"] --> B["PR altera openapi.yaml,<br/>o .md e o CHANGELOG"]
  B --> C{"CI"}
  C -- "lint ok" --> D{"Quebra<br/>compatibilidade?"}
  D -- "não" --> E["Revisão:<br/>dono do produto + back + front"]
  D -- "sim" --> F["Versão maior<br/>e aviso aos consumidores"] --> E
  E --> G["Merge na main"]
  G --> H["Tag &lt;produto&gt;-vX.Y.Z"]
  H --> I["Docs publicadas<br/>no GitHub Pages"]
  H --> J["Back e front sobem<br/>a versão que implementam"]
```

1. Abra um PR que altera `openapi.yaml`, o `.md` e o `CHANGELOG.md` do produto.
2. O CI valida o OpenAPI e compara com a `main` para achar mudanças que quebram consumidores.
3. A revisão envolve o dono do produto (PO), o back e o front.
4. Depois do merge, crie a tag da versão: `ecosys-v1.1.0`.

## Versionamento

[SemVer](https://semver.org/lang/pt-BR/) por produto, em tags `<produto>-vMAIOR.MENOR.CORREÇÃO`, e `info.version` do `openapi.yaml` igual à tag.

| Mudança | Versão |
| --- | --- |
| Rota, campo ou status removido ou renomeado; campo opcional que vira obrigatório no pedido; campo obrigatório que vira opcional na resposta; tipo ou formato mudado | **MAIOR** |
| Rota nova; campo opcional novo; status de erro novo que o consumidor pode tratar como genérico | MENOR |
| Descrição, exemplo, correção de documentação sem efeito no fio | CORREÇÃO |

## Como consumir

- **Back-end** (ex.: `ecosys-back-end`): este repositório entra como **submódulo git** em `contracts/`, fixado na tag que o back implementa. Os testes do back validam as rotas e as respostas contra `contracts/<produto>/openapi.yaml`.

  ```bash
  git submodule add https://github.com/oliveira-sidnei/common-apis-specs-v2.git contracts
  cd contracts && git checkout ecosys-v1.0.0
  ```

- **Front:** use a documentação navegável (GitHub Pages) ou gere o cliente a partir do `openapi.yaml` da tag.

## CI (`.github/workflows/contracts.yml`)

| Quando | O que roda |
| --- | --- |
| Todo PR | `redocly lint` em todos os `*/openapi.yaml`; `oasdiff breaking` contra a `main` (falha se quebrar sem subir a versão maior) |
| Push na `main` | Gera a documentação de cada produto (`redocly build-docs`) e publica no GitHub Pages |

## Dono de cada pasta

Veja `.github/CODEOWNERS`.

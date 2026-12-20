# Flowchart 1 — Single product balcão/prepaid até Ready

Documentação técnica da jornada de smoke E2E do **flowchart admin id=1** (`sales-production` / Venda·produção) no caminho **balcão prepaid de 1 item**.

- **Issue de origem:** [app-community#603](https://github.com/ControleOnline/app-community/issues/603)
- **Programa pai:** [app-community#601](https://github.com/ControleOnline/app-community/issues/601)
- **Admin flowchart:** [flowcharts/1](https://admin.controleonline.com/admin/flowcharts/1)
- **Catálogo de negócio:** `fluxo: compra-fluxo` (skill [smoke-test-flows.md](https://github.com/ControleOnline/agents-brain-community/blob/master/agents/skills/shared/quality/smoke-test-flows.md))
- **Espelho no app:** [Smoke Test Flows](https://github.com/ControleOnline/app-community/wiki/Smoke-Test-Flows)

## Objetivo

Provar, com evidência visual completa, a cadeia:

`pdvMode → counterFlow → checkout → invoice → saleOrder → queueMaterialization → PPC → ready`

para **um único produto** no modo **balcão / prepaid** (sem mesa, sem comanda, sem delivery, sem multi-item).

## Escopo e fora de escopo

| Inclui | Não inclui |
| --- | --- |
| Login ADMIN | Mesa / comanda |
| Device PDV | Delivery |
| POS modo balcão + single-item | Multi-item / multi-comanda |
| Checkout + invoice (dinheiro) | Cobrança na saída / garçom |
| Conference display + Ready | Item sem queue (ver #609) e PCP com queue completa (ver #608) |

## Nós do flowchart 1 exercitados

| Nó | Papel nesta jornada |
| --- | --- |
| `pdvMode` | Operação em device PDV |
| `counterFlow` | Atendimento balcão (não mesa) |
| `checkout` | Tela de pagamento / single-item |
| `invoice` | POST `/invoices` (pagamento à vista) |
| `saleOrder` | Pedido de venda materializado |
| `queueMaterialization` | Avaliação de fila/produção |
| `PPC` | Display de conferência |
| `ready` | POST `/orders/{id}/ready` |

## Encaixe por visão (`APP_TYPE`)

Referência: [MODOS_OPERACAO.md](https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md).

| Visão | O que faz nesta jornada | O que **não** deve assumir |
| --- | --- | --- |
| `ADMIN` / login | Autenticação inicial do operador de teste | Operação de caixa |
| `MANAGER` (devices) | Listagem/configuração de devices PDV | Checkout local no device manager |
| `POS` (`ui-orders`) | Catálogo, seleção de 1 item, checkout prepaid, invoice | Produção física / display de cozinha |
| `PPC` | Conference display e transição para Ready | Venda/caixa |

Módulo dono do smoke e dos helpers: **`ui-orders`**. Cross-módulos usados só via rotas já existentes (`/sign-in-page`, `/devices-index`, `/add-product-screen`, `/display-order-conference`).

## Artefatos de implementação

| Arquivo | Função |
| --- | --- |
| `src/tests/browser/pos/flowchart-1-single-product-prepaid.spec.js` | Spec Playwright da jornada |
| `src/tests/browser/pos/flowchart-1-evidence.js` | Manifesto + prints obrigatórios + `flowchartIds: [1]` |
| `src/tests/browser/pos/flowchart-1-prepaid-helpers.js` | Bootstrap de mocks POS, rotas extras, passos de UI |
| Unit do manifesto | `flowchart1PrepaidManifest.test.js` (quando presente no tree) |

Regras de tamanho: cada arquivo de entrega ≤ 500 linhas (`code-quality.md`).

## Gate de evidência visual (obrigatório)

Prints mínimos (ids estáveis no manifesto):

1. `login` — tela de login ADMIN  
2. `device` — devices / PDV  
3. `pos` — POS balcão / prepaid / single-item  
4. `produto-no-pedido` — produto único no pedido  
5. `checkout-pago` — checkout / invoice paga  
6. `fila-production-ou-conference` — PPC conference / fila  
7. `ready` — pedido Ready  

O manifesto JSON deve conter no mínimo:

```json
{
  "flowchartIds": [1],
  "flowchartLinks": ["https://admin.controleonline.com/admin/flowcharts/1"],
  "fluxo": "compra-fluxo",
  "suite": "flowchart-1-single-product-prepaid",
  "nodes": ["pdvMode", "counterFlow", "checkout", "invoice", "saleOrder", "queueMaterialization", "PPC", "ready"],
  "productionSteps": [
    "queueMaterialization",
    "PPC conference display",
    "Ready (POST /orders/{id}/ready)"
  ],
  "steps": [ /* um entry por print */ ]
}
```

`assertCompleteEvidence` falha se faltar qualquer id de `REQUIRED_PRINT_STEPS`. QA **deve recusar** se a evidência não permitir reconstruir a jornada só com os prints (mesmo critério do gate em [agents-brain-community#177](https://github.com/ControleOnline/agents-brain-community/issues/177)).

## Passos da jornada (resumo técnico)

1. **Login ADMIN** — `mockPublicLoginApi` + `/sign-in-page`.  
2. **Device PDV** — bootstrap de mocks POS + `/devices-index`.  
3. **POS catálogo** — `/add-product-screen?id=123&resumeExistingOrder=true&singleItemMode=true` (produto de exemplo “Coxinha”).  
4. **Seleção de 1 item** — radio do produto → `PUT /orders/123/replace-products` → navegação para checkout.  
5. **Pagamento cash** — “Receber em dinheiro” → valor → `POST /invoices` → histórico.  
6. **Conference** — `/display-order-conference?orderId=123&id=123`.  
7. **Ready** — ação “Pedido pronto” → `POST /orders/123/ready`.

Os backends de pedido/invoice/display são **mockados** no browser (helpers); o smoke valida a cadeia de UI + contratos de rota esperados, não o ambiente de produção real.

## Relação com outras jornadas do flowchart 1

| Issue | Jornada |
| --- | --- |
| [#602](https://github.com/ControleOnline/app-community/issues/602) | Helpers compartilhados (login ADMIN, device, switch app) |
| **#603 (esta)** | Single product balcão/prepaid → Ready |
| [#604](https://github.com/ControleOnline/app-community/issues/604) | Garçom + mesas |
| [#605](https://github.com/ControleOnline/app-community/issues/605) | Garçom + mesas + comandas |
| [#606](https://github.com/ControleOnline/app-community/issues/606) | Garçom fecha mesa e cobra no POS |
| [#607](https://github.com/ControleOnline/app-community/issues/607) | ON CHECKOUT multi-comanda |
| [#608](https://github.com/ControleOnline/app-community/issues/608) | PCP com queue (production → print → conference → ready) |
| [#609](https://github.com/ControleOnline/app-community/issues/609) | Item sem queue → conference (sem bypass PCP) |

## Links relacionados

| Destino | URL |
| --- | --- |
| App Home (smoke catalog) | https://github.com/ControleOnline/app-community/wiki/Smoke-Test-Flows |
| ui-orders Home | [Home](Home) |
| Skill canônica | https://github.com/ControleOnline/agents-brain-community/blob/master/agents/skills/shared/quality/smoke-test-flows.md |
| Gate flowchartIds | https://github.com/ControleOnline/agents-brain-community/issues/177 |
| MODOS_OPERACAO | https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md |

## Fora de escopo desta página

- Inventário completo de todos os smokes do monorepo.  
- Alteração do catálogo oficial de `fluxo:` (somente humano).  
- Tutoriais para cliente final (trilha `tutorial-assistant` / Central de Ajuda).

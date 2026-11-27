# Data Model: Núcleo Financeiro

**Feature**: `002-nucleo-financeiro` | **Date**: 2026-11-27

Todas as tabelas têm `id bigint`, `created_at` e `updated_at`. Valores monetários em centavos
(`bigint`, ver research R1). Toda tabela de domínio tem `user_id` (direta ou pelo pai), e toda leitura
parte de `Current.user` (Princípio VI).

```mermaid
erDiagram
  users ||--o{ accounts : ""
  users ||--o{ credit_cards : ""
  users ||--o{ categories : ""
  users ||--o{ tags : ""
  users ||--o{ transactions : ""
  categories ||--o{ categories : "subcategorias"
  accounts ||--o{ transactions : ""
  credit_cards ||--o{ card_statements : ""
  credit_cards ||--o{ installment_plans : ""
  card_statements ||--o{ transactions : "compras e parcelas"
  card_statements ||--o{ statement_payments : ""
  accounts ||--o{ statement_payments : ""
  installment_plans ||--o{ transactions : "parcelas"
  categories ||--o{ transactions : ""
  transactions ||--o{ taggings : ""
  tags ||--o{ taggings : ""
```

---

## accounts

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `name` | `string` | `null: false`; único por pessoa (`index [user_id, name] unique`) |
| `kind` | `string` | `null: false`; enum `bank` (conta bancária), `wallet` (carteira) |
| `initial_balance_cents` | `bigint` | `null: false`, `default: 0`; pode ser negativo |
| `archived_at` | `datetime` | `null` = ativa |

**Derivado**: `balance_cents(on: hoje)` = `initial_balance_cents + Σ receitas − Σ despesas −
Σ pagamentos de fatura`, com data `<= on` (R4).

**Ciclo de vida**: ativa ⇄ arquivada (`archive!` / `unarchive!`). `destroy` só quando não há
transações nem pagamentos (`has_many ..., dependent: :restrict_with_error`).

---

## credit_cards

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `name` | `string` | `null: false`; único por pessoa |
| `limit_cents` | `bigint` | `null: false`; `CHECK (limit_cents > 0)` |
| `closing_day` | `integer` | `null: false`; `CHECK BETWEEN 1 AND 31` |
| `due_day` | `integer` | `null: false`; `CHECK BETWEEN 1 AND 31` |
| `archived_at` | `datetime` | `null` = ativo |

**Derivado**: `available_limit_cents` = `limit_cents − Σ compras e parcelas + Σ pagamentos` (R6);
`current_statement` = fatura do ciclo de hoje (R5).

---

## card_statements

| Coluna | Tipo | Regras |
|---|---|---|
| `credit_card_id` | `references` | `null: false`, FK |
| `closes_on` | `date` | `null: false`; único por cartão (`index [credit_card_id, closes_on] unique`) |
| `due_on` | `date` | `null: false` |

**Derivado**: `total_cents` (Σ transações), `paid_cents` (Σ pagamentos), `remaining_cents`.

**Situação** (sem coluna):

| Situação | Condição |
|---|---|
| `open` | `closes_on >= hoje` |
| `closed` | fechada e `paid_cents = 0` |
| `partially_paid` | `0 < paid_cents < total_cents` |
| `paid` | `paid_cents >= total_cents` e fechada |

**Criação**: `CardStatement.for!(credit_card, date)` aplica a regra de ciclo do R5 e faz
`find_or_create_by!`.

---

## statement_payments

| Coluna | Tipo | Regras |
|---|---|---|
| `card_statement_id` | `references` | `null: false`, FK |
| `account_id` | `references` | `null: false`, FK; conta da mesma pessoa e ativa |
| `amount_cents` | `bigint` | `null: false`; `CHECK (amount_cents > 0)` |
| `paid_on` | `date` | `null: false` |

Debita a conta (entra no saldo) e não entra em totais de despesa (FR-011). Pagar mais que o restante
é recusado.

---

## categories

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `parent_id` | `references categories` | `null` = categoria-mãe; FK |
| `name` | `string` | `null: false`; único por `[user_id, parent_id, name]` com `NULLS NOT DISTINCT` |
| `kind` | `string` | `null: false`; enum `income`, `expense`; subcategoria herda o da mãe |
| `icon` | `string` | `null: false`; um de `Category::ICONS` |
| `color` | `string` | `null: false`; um de `Category::COLORS` |

**Validações**: a mãe não pode ser subcategoria (dois níveis); a mãe pertence à mesma pessoa.

**Exclusão** (FR-016): `Category#destroy_moving_transactions_to(other_or_nil)` move transações e
subcategorias antes de excluir; o `destroy` direto é bloqueado quando há uso.

**Iniciais**: `Category::DEFAULTS`, semeadas em `after_create_commit` do `User` (R12).

---

## tags e taggings

**tags**

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `name` | `string` | `null: false`; normalizado (strip, minúsculas); único por pessoa |

**taggings**

| Coluna | Tipo | Regras |
|---|---|---|
| `transaction_id` | `references` | `null: false`, FK, `on_delete: :cascade` |
| `tag_id` | `references` | `null: false`, FK, `on_delete: :cascade` |

Índice único `[transaction_id, tag_id]`.

---

## installment_plans

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `credit_card_id` | `references` | `null: false`, FK |
| `description` | `string` | `null: false` |
| `total_cents` | `bigint` | `null: false`; `CHECK (total_cents > 0)` |
| `installments_count` | `integer` | `null: false`; `CHECK BETWEEN 2 AND 24` |
| `purchased_on` | `date` | `null: false` |
| `category_id` | `references` | opcional |
| `notes` | `text` | opcional |

**Comportamento** (R7): ao salvar, regera as parcelas numa transação de banco. Parcela `n` =
`total.divmod(count)`, com o resto somado à parcela 1, no ciclo de `purchased_on >> (n − 1)`. As tags
do plano são copiadas para cada parcela.

---

## transactions

| Coluna | Tipo | Regras |
|---|---|---|
| `user_id` | `references` | `null: false`, FK |
| `kind` | `string` | `null: false`; enum `income`, `expense` (extensível para `transfer`, `adjustment` do ERD) |
| `amount_cents` | `bigint` | `null: false`; `CHECK (amount_cents > 0)` |
| `occurred_on` | `date` | `null: false` |
| `description` | `string` | `null: false` |
| `notes` | `text` | opcional |
| `source` | `string` | `null: false`, `default: "manual"`; enum `manual` (FR-020: novos valores só são acrescentados) |
| `account_id` | `references` | FK; exatamente um entre `account_id` e `credit_card_id` (`CHECK num_nonnulls(...) = 1`) |
| `credit_card_id` | `references` | FK |
| `card_statement_id` | `references` | FK; obrigatório quando `credit_card_id` presente |
| `category_id` | `references` | FK, opcional; `on_delete: :nullify` |
| `installment_plan_id` | `references` | FK, opcional, `on_delete: :cascade` |
| `installment_number` | `integer` | presente sse `installment_plan_id` presente |

**Índices**: `[user_id, occurred_on]`, `[account_id, occurred_on]`, `[credit_card_id]`,
`[card_statement_id]`, `[category_id]`.

**Validações**:
- `kind` de transação no cartão é sempre `expense` (estorno fora da fase).
- A categoria tem o mesmo `kind` da transação e pertence à mesma pessoa.
- A conta ou o cartão pertence à mesma pessoa e está ativo na criação.
- Parcelas não são editadas uma a uma: a edição passa pelo `InstallmentPlan`.

**Ao salvar uma compra no cartão**: `card_statement = CardStatement.for!(credit_card, occurred_on)`.

---

## Objetos sem tabela

| Objeto | Papel |
|---|---|
| `TransactionSearch` | Busca e filtros (FR-022 a FR-024) sobre `Current.user.transactions`; devolve relation paginada e totais de receita/despesa (R10) |
| `Dashboard::Summary` | Saldo consolidado, receitas/despesas do mês, gastos por categoria-mãe, despesas por tag e últimas movimentações (FR-025, FR-026) |

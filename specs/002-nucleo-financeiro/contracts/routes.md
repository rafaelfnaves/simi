# Contrato de Interface: rotas HTML

**Feature**: `002-nucleo-financeiro` | **Date**: 2026-11-27

O SIMI segue sem API pública. A superfície são rotas HTML autenticadas. Toda rota abaixo exige
sessão, e todo `:id` é resolvido dentro de `Current.user` — id de outra pessoa responde `404`
(FR-027). Falha de validação reexibe o formulário com `422`; sucesso redireciona com `303 See Other`
nos verbos não-GET.

## routes.rb

```ruby
resources :accounts do
  resource :archive, only: %i[ create destroy ], module: :accounts
end

resources :credit_cards do
  resource :archive, only: %i[ create destroy ], module: :credit_cards
  resources :statements, only: :show, module: :credit_cards do
    resources :payments, only: %i[ new create destroy ]
  end
end

resources :categories, except: :show
resources :transactions, except: :show
resources :installment_plans, only: %i[ new create edit update destroy ]
```

## Contas

| Verbo | Caminho | Ação | Sucesso |
|---|---|---|---|
| `GET` | `/accounts` | `accounts#index` | contas ativas com saldo, total; arquivadas em seção recolhida |
| `GET` | `/accounts/new` | `accounts#new` | formulário |
| `POST` | `/accounts` | `accounts#create` | `/accounts` |
| `GET` | `/accounts/:id` | `accounts#show` | saldo e transações da conta (via `TransactionSearch`) |
| `GET` | `/accounts/:id/edit` | `accounts#edit` | formulário |
| `PATCH` | `/accounts/:id` | `accounts#update` | `/accounts/:id` |
| `DELETE` | `/accounts/:id` | `accounts#destroy` | `/accounts`; com transações → volta com alerta sugerindo arquivar |
| `POST` | `/accounts/:id/archive` | `accounts/archives#create` | `/accounts` |
| `DELETE` | `/accounts/:id/archive` | `accounts/archives#destroy` | `/accounts/:id` |

**Parâmetros**: `params.expect(account: [ :name, :kind, :initial_balance ])` — `initial_balance` em
reais (`"1.234,56"` ou `"1234.56"`), convertido para centavos no model.

## Cartões e faturas

| Verbo | Caminho | Ação | Sucesso |
|---|---|---|---|
| `GET` | `/credit_cards` | `credit_cards#index` | cartões com limite disponível e fatura atual |
| `GET` / `POST` | `/credit_cards/new`, `/credit_cards` | `new` / `create` | `/credit_cards` |
| `GET` | `/credit_cards/:id` | `credit_cards#show` | limite, fatura atual e lista de faturas |
| `GET` / `PATCH` | `/credit_cards/:id/edit`, `/credit_cards/:id` | `edit` / `update` | `/credit_cards/:id` |
| `DELETE` | `/credit_cards/:id` | `credit_cards#destroy` | só sem compras; senão alerta sugerindo arquivar |
| `POST` / `DELETE` | `/credit_cards/:id/archive` | `credit_cards/archives` | arquiva / reativa |
| `GET` | `/credit_cards/:credit_card_id/statements/:id` | `credit_cards/statements#show` | compras, parcelas, pagamentos e situação da fatura |
| `GET` | `.../statements/:statement_id/payments/new` | `credit_cards/payments#new` | formulário, valor sugerido = restante |
| `POST` | `.../statements/:statement_id/payments` | `credit_cards/payments#create` | fatura; acima do restante → `422` |
| `DELETE` | `.../statements/:statement_id/payments/:id` | `credit_cards/payments#destroy` | fatura |

**Parâmetros**: `credit_card: [ :name, :limit, :closing_day, :due_day ]`;
`statement_payment: [ :amount, :paid_on, :account_id ]`.

## Categorias

| Verbo | Caminho | Ação | Sucesso |
|---|---|---|---|
| `GET` | `/categories` | `categories#index` | mães com subcategorias, separadas por receita/despesa |
| `GET` / `POST` | `/categories/new`, `/categories` | `new` / `create` | `/categories`; `?parent_id=` pré-seleciona a mãe |
| `GET` / `PATCH` | `/categories/:id/edit`, `/categories/:id` | `edit` / `update` | `/categories` |
| `DELETE` | `/categories/:id` | `categories#destroy` | sem uso → exclui; em uso → exige `move_to_id` (id ou vazio = sem categoria) |

**Parâmetros**: `category: [ :name, :kind, :icon, :color, :parent_id ]`; `move_to_id` no destroy.

## Transações

| Verbo | Caminho | Ação | Sucesso |
|---|---|---|---|
| `GET` | `/transactions` | `transactions#index` | lista filtrada, paginada, com totais |
| `GET` / `POST` | `/transactions/new`, `/transactions` | `new` / `create` | `/transactions` |
| `GET` / `PATCH` | `/transactions/:id/edit`, `/transactions/:id` | `edit` / `update` | `/transactions`; parcela → redireciona para o plano |
| `DELETE` | `/transactions/:id` | `transactions#destroy` | `/transactions`; parcela → recusado, apontando para o plano |

**Parâmetros de escrita**: `transaction: [ :kind, :amount, :occurred_on, :description, :notes,
:account_id, :credit_card_id, :category_id, :tag_list ]`. `source` nunca vem do formulário: o
controller grava `manual`.

**Parâmetros de busca** (`GET /transactions`, todos opcionais e combináveis):

| Parâmetro | Exemplo | Efeito |
|---|---|---|
| `q` | `mercado` | descrição contém o termo, sem caixa nem acento |
| `from`, `to` | `2026-11-01` | período inclusivo de `occurred_on` |
| `account_id` | `12` | só a conta |
| `credit_card_id` | `3` | só o cartão |
| `category_id` | `7` | a categoria e suas subcategorias |
| `tag` | `viagem` | transações com a tag |
| `kind` | `expense` | `income` ou `expense` |
| `page` | `2` | página de 50 |

Filtros com ids de outra pessoa são ignorados (resultado vazio), nunca vazam dados.

## Compras parceladas

| Verbo | Caminho | Ação | Sucesso |
|---|---|---|---|
| `GET` / `POST` | `/installment_plans/new`, `/installment_plans` | `new` / `create` | fatura da primeira parcela |
| `GET` / `PATCH` | `/installment_plans/:id/edit`, `/installment_plans/:id` | `edit` / `update` | regera as parcelas |
| `DELETE` | `/installment_plans/:id` | `installment_plans#destroy` | exclui o plano e todas as parcelas |

**Parâmetros**: `installment_plan: [ :credit_card_id, :description, :total, :installments_count,
:purchased_on, :category_id, :notes, :tag_list ]`.

## Navegação

`Components::MainNav` passa a ligar Transações, Contas, Cartões e Categorias às rotas acima (hoje são
destinos previstos). O dashboard (`GET /`) troca os valores fixos por `Dashboard::Summary`.

# Implementation Plan: Núcleo Financeiro — Contas, Cartões, Categorias e Transações

**Branch**: `002-nucleo-financeiro` | **Date**: 2026-11-27 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-nucleo-financeiro/spec.md`

## Summary

Dar ao SIMI o seu domínio financeiro: contas e carteiras com saldo, cartões com faturas, pagamentos e
compras parceladas, categorias de dois níveis com ícone e cor, tags, transações com origem
rastreável, busca e filtros, e o dashboard da Fase 1 alimentado com dados reais (menos a evolução
mensal).

O desenho é Rails puro: oito tabelas novas, models com as regras de domínio, dois objetos de
consulta sem tabela (`TransactionSearch` e `Dashboard::Summary`) e controllers REST finos. Dinheiro em
centavos inteiros, saldo e limite calculados na leitura em vez de contadores mantidos por callback,
e faturas materializadas para que pagamentos e edição do dia de fechamento não reescrevam o passado
(research R1, R4, R5).

## Technical Context

**Language/Version**: Ruby 4.0.6

**Primary Dependencies**: as mesmas da Fase 1 — Rails 8.1.3, phlex-rails 2.4 + ruby_ui 1.6,
tailwindcss-rails 4.6 + tailwind_merge, importmap com turbo-rails e stimulus-rails. **Nenhuma gem
nova.**

**Storage**: PostgreSQL 18. Habilita a extensão `unaccent` (research R8). `vector` segue
desabilitada até a Fase 3.

**Testing**: RSpec 8 + FactoryBot + FFaker. Specs de model para cada regra de cálculo (saldo, ciclo
de fatura, limite, parcelas, situação da fatura), request specs por controller incluindo o caso de
id de outra pessoa, e specs de componente para os componentes novos.

**Target Platform**: a mesma da Fase 1 — monólito servido por Puma/Thruster, publicado com Kamal.

**Project Type**: monólito Rails com renderização no servidor.

**Performance Goals**: SC-003 — busca e filtros com resposta imediata para 5.000 transações por
pessoa, sustentada pelos índices `[user_id, occurred_on]` e `[account_id, occurred_on]` e por
paginação de 50.

**Constraints**: sem Node, sem Redis, sem gems novas (Princípio V); nenhum `.erb` novo (Princípio
II); valores e descrições fora de logs e Sentry (Princípio VI); interface utilizável a partir de
360 px.

**Scale/Scope**: uso individual; 8 tabelas, cerca de 11 controllers e 25 telas e componentes.

**Validação local**: o ambiente de desenvolvimento desta sessão não tem acesso ao Docker Hub nem ao
RubyGems; a suíte é validada pelo job `test` do GitHub Actions a cada push.

## Constitution Check

*GATE: verificado antes da Fase 0 e revisto após a Fase 1.*

| Princípio | Avaliação | Situação |
|---|---|---|
| I. Rails Omakase | Regras em models (`Account#balance_cents`, `CardStatement.for!`, `InstallmentPlan` regerando parcelas). Objetos de consulta em `app/models/` como `ActiveModel::Model`, sem pasta `services/`. Controllers REST com `params.expect`; arquivar é um recurso singular (`resource :archive`) em vez de ação customizada. | **Passa** |
| II. Phlex, nunca ERB | Todas as telas em `app/views/**/*.rb`; formulários, tabelas, badges e estados vazios com RubyUI. Ícones de categoria como SVG inline num componente; cores como classes Tailwind literais (R11). | **Passa** |
| III. Specs junto do código | Cada história entra com specs de model, request e componente no mesmo change set. Os cenários numéricos do quickstart viram exemplos de spec com valores exatos. | **Passa** |
| IV. Código autoexplicativo | Regras de negócio não óbvias (ajuste de último dia do mês, resto da parcela, pagamento fora das despesas) ganham comentário de *porquê*; o resto se explica pelos nomes. | **Passa** |
| V. Uma stack sem graça | Nenhuma gem, serviço ou pacote JS novo. Paginação e tags resolvidas sem biblioteca (R9, R13). `unaccent` é extensão nativa do Postgres. | **Passa** |
| VI. Dado financeiro é privado | Toda query parte de `Current.user`; ids de outra pessoa dão 404; filtros com id alheio dão resultado vazio. Validações de pertencimento em todas as associações cruzadas (categoria, conta, cartão). `limit` e `total` entram em `filter_parameters`, e `spec/config/data_privacy_spec.rb` cobre os novos nomes. | **Passa** |

**Revisão pós-Fase 1**: o desenho manteve o que foi avaliado acima. Nenhuma violação a justificar.

## Project Structure

### Documentation (this feature)

```text
specs/002-nucleo-financeiro/
├── plan.md              # Este arquivo
├── spec.md              # Especificação aprovada
├── research.md          # Fase 0 — decisões de modelagem
├── data-model.md        # Fase 1 — tabelas, regras e estados
├── quickstart.md        # Fase 1 — roteiro de validação com valores exatos
├── contracts/
│   └── routes.md        # Fase 1 — rotas e parâmetros
├── checklists/
│   └── requirements.md  # Checklist de qualidade da spec
└── tasks.md             # Fase 2 — gerado por /speckit-tasks
```

### Source Code (repository root)

```text
app/
├── controllers/
│   ├── accounts_controller.rb
│   ├── accounts/archives_controller.rb
│   ├── credit_cards_controller.rb
│   ├── credit_cards/archives_controller.rb
│   ├── credit_cards/statements_controller.rb
│   ├── credit_cards/payments_controller.rb
│   ├── categories_controller.rb
│   ├── transactions_controller.rb
│   ├── installment_plans_controller.rb
│   ├── dashboard_controller.rb              # passa a usar Dashboard::Summary
│   └── concerns/paginated.rb
├── models/
│   ├── account.rb
│   ├── credit_card.rb
│   ├── card_statement.rb
│   ├── statement_payment.rb
│   ├── category.rb
│   ├── tag.rb
│   ├── tagging.rb
│   ├── transaction.rb
│   ├── installment_plan.rb
│   ├── transaction_search.rb
│   ├── dashboard/summary.rb
│   ├── concerns/archivable.rb               # accounts e credit_cards
│   ├── concerns/monetizable.rb              # leitor/escritor decimal sobre *_cents
│   └── user.rb                              # associações e categorias iniciais
├── components/
│   ├── category_icon.rb
│   ├── category_badge.rb
│   ├── tag_list.rb
│   ├── transaction_row.rb
│   ├── transaction_filters.rb
│   ├── statement_status_badge.rb
│   ├── pagination.rb
│   └── main_nav.rb                          # links reais
└── views/
    ├── accounts/{index,show,new,edit,form}.rb
    ├── credit_cards/{index,show,new,edit,form}.rb
    ├── credit_cards/statements/show.rb
    ├── credit_cards/payments/new.rb
    ├── categories/{index,new,edit,form}.rb
    ├── transactions/{index,new,edit,form}.rb
    ├── installment_plans/{new,edit,form}.rb
    └── dashboard/show.rb                    # recebe o summary

db/migrate/
├── *_enable_unaccent.rb
├── *_create_accounts.rb
├── *_create_credit_cards.rb
├── *_create_card_statements.rb
├── *_create_categories.rb
├── *_create_tags_and_taggings.rb
├── *_create_installment_plans.rb
├── *_create_transactions.rb
├── *_create_statement_payments.rb
└── *_seed_default_categories_for_existing_users.rb

spec/
├── models/        # um arquivo por model + transaction_search + dashboard/summary
├── requests/      # um arquivo por controller, cada um com o caso "registro de outra pessoa → 404"
├── components/    # componentes novos
└── factories/     # accounts, credit_cards, categories, tags, transactions, installment_plans
```

**Structure Decision**: monólito Rails no layout padrão, como na Fase 1. Namespaces de controller
(`accounts/`, `credit_cards/`) só para os recursos aninhados.

## Complexity Tracking

Nenhuma violação da constituição a justificar.

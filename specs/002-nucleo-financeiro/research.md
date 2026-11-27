# Research: Núcleo Financeiro — Contas, Cartões, Categorias e Transações

**Feature**: `002-nucleo-financeiro` | **Date**: 2026-11-27

Decisões tomadas contra o código e o schema atuais do repositório (`db/schema.rb` na versão
`2026_09_15_005215`, `Gemfile.lock`). Nenhuma gem nova é necessária.

---

## R1. Como representar dinheiro

**Decisão**: valores em centavos, em colunas `bigint` com sufixo `_cents` (`amount_cents`,
`initial_balance_cents`, `limit_cents`). O model expõe um leitor/escritor decimal (`amount`) para
formulários, e `Components::Money` continua sendo o único ponto de formatação.

**Rationale**: inteiros não arredondam. O SC-002 exige saldo exato ao centavo, e a divisão de
parcelas (FR-012) precisa de aritmética inteira para distribuir o resto sem perder centavo.

**Alternativas**: `decimal(12,2)` — exato no banco, mas convida a misturar `Float` no Ruby; gem
`money-rails` — gem nova e camada extra para uma única moeda (Princípio V).

---

## R2. Chaves primárias

**Decisão**: `bigint`, como `users` e `sessions` já usam.

**Rationale**: o ERD v1.1 previa UUIDs, mas a Fase 1 entrou em produção com `bigint`. Misturar os
dois tipos de chave no mesmo banco complica foreign keys e factories sem ganho nesta fase. A
exposição de ids sequenciais não é problema porque toda leitura é escopada por `Current.user`
(Princípio VI) e responde 404 para id alheio.

**Alternativas**: UUID só nas tabelas novas — inconsistente; migrar `users` para UUID — fora do
escopo e arriscado.

---

## R3. Nome do model de transação

**Decisão**: `Transaction`, tabela `transactions`.

**Rationale**: é o termo do PRD e do ERD. O Rails 7.2+ define `ActiveRecord::Transaction`, mas a
constante fica dentro do namespace `ActiveRecord` e não colide com um `::Transaction` de topo; apps
Rails 8 de finanças pessoais em produção usam esse mesmo nome. O spec de model cobre a resolução da
constante (`Transaction.name == "Transaction"` e `Transaction < ApplicationRecord`).

**Alternativas**: `Entry` ou `Movement` — evitam qualquer ambiguidade, mas divergem do vocabulário
do domínio. Fica como plano B se a suíte acusar conflito.

---

## R4. Saldo da conta: calculado ou armazenado

**Decisão**: calculado na leitura — `initial_balance_cents + receitas − despesas − pagamentos de
fatura` com data até hoje — numa única query agregada por conta (e uma agregada para a lista).

**Rationale**: um contador armazenado precisa ser mantido em create, update (inclusive troca de
conta), destroy e pagamento, e diverge silenciosamente se algum caminho falhar — exatamente o tipo
de erro que o Princípio III quer evitar. Com o volume esperado (SC-003: 5.000 transações por pessoa)
e um índice `(account_id, occurred_on)`, a soma é imediata.

**Alternativas**: coluna `balance_cents` atualizada por callbacks — mais rápida, mais frágil;
reavaliar só se uma medição mostrar lentidão.

---

## R5. Faturas: materializadas ou derivadas

**Decisão**: tabela `card_statements`, uma linha por ciclo (`credit_card_id`, `closes_on`, `due_on`).
Criada sob demanda (`find_or_create_by!`) quando a primeira compra ou parcela cai no ciclo. Cada
compra guarda `card_statement_id`. A situação é derivada: aberta (`closes_on >= hoje`), fechada,
parcialmente paga ou paga, conforme a soma dos pagamentos.

**Rationale**: pagamentos precisam apontar para algo (FR-010), e a fatura de uma compra não pode
mudar se o dia de fechamento do cartão for editado depois. Guardar a fatura congela o ciclo.

**Regra de ciclo** (`CardStatement.cycle_for(card, date)`):
1. Fechamento do mês de `date` = `min(closing_day, último dia do mês)`.
2. Se `date <= fechamento`, o ciclo fecha nesse dia; senão, fecha no fechamento do mês seguinte
   (mesmo ajuste de último dia).
3. Vencimento = `due_day` no mês do fechamento se `due_day > closing_day`; senão no mês seguinte,
   com o mesmo ajuste.

**Alternativas**: calcular a fatura só pela data — não suporta pagamentos nem edição do dia de
fechamento.

---

## R6. Limite disponível

**Decisão**: `limit_cents − (soma de todas as compras e parcelas do cartão) + (soma de todos os
pagamentos do cartão)`.

**Rationale**: atende ao FR-012 (parcelado consome o total no ato, porque todas as parcelas existem
desde a compra) e ao FR-010 (pagamento libera o valor pago) com uma única fórmula, sem estado extra.

---

## R7. Compras parceladas

**Decisão**: tabela `installment_plans` (`credit_card_id`, `total_cents`, `installments_count`,
`purchased_on`) e uma `Transaction` por parcela, com `installment_plan_id` e `installment_number`.
Criar, editar ou excluir passa pelo plano, que regera as parcelas dentro de uma transação de banco.

**Divisão**: `total_cents.divmod(count)`; o resto vai para a primeira parcela (FR-012). A parcela
`n` cai no ciclo de `purchased_on` deslocado `n − 1` meses, pela regra do R5.

**Rationale**: as parcelas aparecem na busca, nos filtros e no dashboard como qualquer despesa, sem
caso especial. O plano é o agregado que garante que elas mudam juntas (FR-013).

**Alternativas**: uma só transação com contagem de parcelas — obrigaria todo relatório a expandir
parcelas em tempo de consulta.

---

## R8. Busca sem acento

**Decisão**: habilitar a extensão `unaccent` (já presente na imagem `pgvector/pgvector:pg18` e no
Postgres do CI) e filtrar com `unaccent(description) ILIKE unaccent(?)`, com o termo passado por
`sanitize_sql_like`.

**Rationale**: atende ao FR-022 sem gem. Toda busca já é limitada por `user_id`, então a varredura
fica restrita a poucos milhares de linhas.

**Alternativas**: `pg_trgm` com índice GIN sobre um wrapper imutável de `unaccent` — fica para
quando o volume pedir; `pg_search` — gem nova.

---

## R9. Paginação

**Decisão**: `limit`/`offset` com 50 por página, num concern pequeno, com links "anterior/próxima".

**Rationale**: o volume não justifica uma gem (Princípio V), e não há rolagem infinita na UI.

---

## R10. Filtros e busca como objeto

**Decisão**: `TransactionSearch` (`ActiveModel::Model` + `ActiveModel::Attributes`) em
`app/models/`, recebendo `Current.user` e os parâmetros, e devolvendo a relation filtrada e os
totais.

**Rationale**: mantém o controller fino (Princípio I) e deixa cada filtro testável isoladamente.

---

## R11. Ícones e cores de categoria

**Decisão**: listas fechadas em constantes do model: cerca de 20 nomes de ícone (SVG inline
renderizados por um componente `CategoryIcon`) e cerca de 10 cores mapeadas para classes Tailwind
escritas por extenso no código, para o compilador do Tailwind enxergá-las.

**Rationale**: valores livres quebram o build do Tailwind (classe montada em tempo de execução não é
gerada) e abrem espaço para CSS arbitrário (Princípio II).

---

## R12. Categorias iniciais

**Decisão**: `User` ganha `after_create_commit :seed_default_categories`, e uma migration de dados
semeia os usuários já existentes. A lista vive em `Category::DEFAULTS`.

**Rationale**: atende ao FR-015 ("no primeiro acesso") de forma determinística, sem checagem a cada
request.

---

## R13. Tags no formulário

**Decisão**: um campo de texto com tags separadas por vírgula e um `<datalist>` com as tags
existentes. `Transaction#tag_list=` normaliza (strip, minúsculas) e cria as que faltam.

**Rationale**: sem biblioteca JS nova (Princípio V) e funciona sem Stimulus.

---

## R14. Integridade no banco

**Decisão**: as regras que, se violadas, corrompem números também viram constraints:
- `CHECK (amount_cents > 0)` em transações e pagamentos;
- `CHECK (num_nonnulls(account_id, credit_card_id) = 1)` em `transactions`;
- `CHECK (closing_day BETWEEN 1 AND 31)` e o mesmo para `due_day`;
- índices únicos de nome por pessoa (`NULLS NOT DISTINCT` em categorias, para o nível raiz);
- foreign keys em todas as referências.

**Rationale**: validação de model protege a interface; a constraint protege contra todo o resto
(console, futuras importações da Fase 3).

# Quickstart: validar o Núcleo Financeiro

**Feature**: `002-nucleo-financeiro` | **Date**: 2026-11-27

## Pré-requisitos

- Ambiente da Fase 1 funcionando (ver `specs/001-fundacao/quickstart.md`).
- `docker compose -f docker/compose-dev.yaml up` e `bin/rails db:migrate`.
- A migration habilita `unaccent`; a imagem `pgvector/pgvector:pg18` já traz a extensão.

## Suíte automatizada

```bash
bundle exec rspec
bin/ci
```

No GitHub Actions, o job `test` roda a mesma suíte contra Postgres a cada push na branch
`002-nucleo-financeiro`.

## Roteiro manual

Entre com uma conta confirmada e siga a ordem. Os valores esperados são exatos.

### 1. Contas (US1)

1. Crie "Nubank" (conta bancária, saldo inicial `1000,00`) e "Carteira" (carteira, `50,00`).
2. **Esperado**: lista com R$ 1.000,00 e R$ 50,00; total R$ 1.050,00.
3. Abra a conta de outro usuário trocando o id na URL. **Esperado**: 404.

### 2. Transações (US2)

1. Lance uma despesa de `150,00` em Nubank, hoje. **Esperado**: Nubank R$ 850,00.
2. Lance uma receita de `200,00` em Nubank. **Esperado**: R$ 1.050,00.
3. Edite a despesa trocando a conta para Carteira. **Esperado**: Nubank R$ 1.200,00; Carteira
   -R$ 100,00 (saldo negativo aceito).
4. Tente salvar um lançamento com valor `0`. **Esperado**: 422 com erro no campo valor.
5. Lance uma despesa com data futura. **Esperado**: aparece na lista, não muda o saldo atual.

### 3. Categorias e tags (US3)

1. Abra Categorias. **Esperado**: conjunto inicial presente.
2. Crie a subcategoria "Restaurantes" em "Alimentação" e atribua-a a uma despesa com tags
   `viagem, trabalho`. **Esperado**: ícone, cor e as duas tags na lista.
3. Exclua "Alimentação" escolhendo "sem categoria". **Esperado**: a despesa fica sem categoria.

### 4. Cartões (US4)

1. Crie "Visa" com limite `5000,00`, fechamento dia `5`, vencimento dia `12`.
2. Lance uma compra de `300,00` com data no dia 4 do mês corrente e outra de `100,00` no dia 6.
   **Esperado**: a primeira na fatura que fecha dia 5 deste mês; a segunda na do mês seguinte;
   limite disponível R$ 4.600,00; saldos das contas inalterados.
3. Lance uma compra parcelada de `1000,00` em 3x. **Esperado**: parcelas de R$ 333,34, R$ 333,33 e
   R$ 333,33 em três faturas consecutivas; limite disponível R$ 3.600,00.
4. Pague `200,00` da fatura fechada a partir de Nubank. **Esperado**: fatura parcialmente paga,
   restante R$ 100,00; Nubank cai R$ 200,00; limite sobe R$ 200,00; despesas do mês no dashboard
   não mudam.
5. Exclua a compra parcelada. **Esperado**: as três parcelas somem; limite sobe R$ 1.000,00.

### 5. Busca e filtros (US5)

1. Crie despesas "Mercado Pão de Açúcar" e "MERCADO extra". Busque `mercado` e depois `acucar`.
   **Esperado**: ambas na primeira busca; só a primeira na segunda.
2. Combine período do mês, conta Nubank e tipo despesa. **Esperado**: só correspondentes; totais
   batem com a soma manual.
3. Filtre por uma categoria-mãe. **Esperado**: inclui as transações das subcategorias.

### 6. Dashboard (US6)

1. Abra `/`. **Esperado**: saldo consolidado = soma das contas ativas; receitas e despesas do mês
   incluem compras no cartão e excluem o pagamento de fatura; gastos por categoria somam
   subcategorias na mãe; despesas por projeto agrupam por tag; evolução mensal segue vazia.
2. Com uma conta nova sem lançamentos, todos os blocos mostram o estado vazio da Fase 1.

## Privacidade

- `grep` em `log/development.log` pelos valores e descrições usados acima não deve encontrar nada
  (os filtros da Fase 1 já cobrem `amount`, `balance`, `description` e `notes`; esta fase acrescenta `limit` e `total`).
- `spec/config/data_privacy_spec.rb` deve ganhar os novos nomes de parâmetro.

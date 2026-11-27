# Feature Specification: Núcleo Financeiro — Contas, Cartões, Categorias e Transações

**Feature Branch**: `002-nucleo-financeiro`

**Created**: 2026-11-27

**Status**: Draft

**Input**: User description: "Fase 2 — Núcleo Financeiro (conforme docs/PRD.md, seções 9 e 11). Contas: bancos/contas e carteiras, com saldo. Cartões de crédito: cadastro, limite, dia de fechamento e dia de vencimento. Categorias: categorias e subcategorias, com ícone e cor. Transações: CRUD com receitas e despesas vinculadas a conta ou cartão, categoria, tags, observações e campo de origem rastreável (source: manual nesta fase, extensível para importação/Telegram/Open Finance). Pesquisa por descrição e filtros (período, conta/cartão, categoria, tag, tipo). Fora desta fase: regras de categorização automática, embeddings, importação PDF/CSV, reconciliação, assistente conversacional (fases 3+). Dados escopados por usuário."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Cadastrar onde o dinheiro está (Priority: P1)

A pessoa cadastra as contas bancárias e carteiras que usa, informando nome, tipo e o saldo que cada
uma tem hoje. A partir daí, o SIMI mostra o saldo atual de cada conta e o total somado.

**Why this priority**: Toda transação acontece em algum lugar. Sem contas não há onde lançar
receitas e despesas, e sem saldo inicial os números nunca batem com o extrato real.

**Independent Test**: Cadastrar duas contas com saldos iniciais diferentes, editar uma, arquivar
outra e conferir que a lista e o total refletem cada mudança — já entrega uma visão consolidada do
dinheiro disponível.

**Acceptance Scenarios**:

1. **Given** uma pessoa autenticada sem contas, **When** ela cadastra uma conta com nome, tipo
   (conta bancária ou carteira) e saldo inicial, **Then** a conta aparece na lista com saldo atual
   igual ao saldo inicial.
2. **Given** duas contas ativas, **When** a pessoa abre a lista de contas, **Then** vê o saldo de
   cada uma e o saldo total somado.
3. **Given** uma conta com transações, **When** a pessoa a arquiva, **Then** ela deixa de aparecer
   nas listas e no total, mas suas transações continuam no histórico.
4. **Given** uma conta sem nenhuma transação, **When** a pessoa a exclui, **Then** a conta deixa de
   existir.
5. **Given** a conta de outra pessoa, **When** alguém tenta abri-la, editá-la ou excluí-la, **Then**
   o acesso é negado como se a conta não existisse.

---

### User Story 2 - Registrar receitas e despesas (Priority: P2)

A pessoa lança uma receita ou despesa informando valor, data, descrição, a conta (ou cartão) onde
ocorreu e, opcionalmente, categoria, tags e observações. O saldo da conta reflete o lançamento na
hora. Ela pode corrigir ou excluir qualquer lançamento.

**Why this priority**: É o uso diário do produto. Depende só das contas (US1) e já transforma o SIMI
num registro confiável do que entra e sai.

**Independent Test**: Com uma conta cadastrada, lançar uma receita e uma despesa, editar o valor de
uma, excluir a outra e conferir que o saldo acompanha cada passo.

**Acceptance Scenarios**:

1. **Given** uma conta com saldo de R$ 1.000,00, **When** a pessoa lança uma despesa de R$ 150,00
   nela, **Then** o saldo da conta passa a R$ 850,00.
2. **Given** a mesma conta, **When** a pessoa lança uma receita de R$ 200,00, **Then** o saldo passa
   a R$ 1.050,00.
3. **Given** uma despesa existente, **When** a pessoa altera seu valor ou sua conta, **Then** os
   saldos das contas envolvidas são recalculados.
4. **Given** uma transação existente, **When** a pessoa a exclui, **Then** ela some do histórico e
   deixa de afetar o saldo.
5. **Given** um lançamento feito pela interface, **When** a pessoa o consulta, **Then** a origem
   registrada é "manual".
6. **Given** um lançamento com valor zero, negativo ou sem data, **When** a pessoa tenta salvar,
   **Then** o lançamento é recusado com uma mensagem que aponta o campo inválido.

---

### User Story 3 - Organizar gastos por categoria e tag (Priority: P3)

A pessoa mantém suas categorias e subcategorias, cada uma com ícone e cor, e classifica cada
transação com uma categoria e quantas tags quiser (por exemplo, uma tag "viagem-chile" para agrupar
gastos de um projeto).

**Why this priority**: Classificar é o que dá sentido aos números, mas só tem valor depois que
existem transações (US2).

**Independent Test**: Criar uma categoria com subcategoria, atribuí-la a uma transação com duas tags
e conferir que a transação exibe categoria, ícone, cor e tags.

**Acceptance Scenarios**:

1. **Given** uma pessoa recém-cadastrada, **When** ela abre Categorias pela primeira vez, **Then**
   encontra um conjunto inicial de categorias comuns de receita e despesa, que pode editar ou
   remover.
2. **Given** uma categoria "Alimentação", **When** a pessoa cria a subcategoria "Restaurantes"
   dentro dela, **Then** a subcategoria aparece agrupada sob a categoria-mãe.
3. **Given** uma transação, **When** a pessoa lhe atribui uma subcategoria e as tags "viagem" e
   "trabalho", **Then** a transação passa a exibir a categoria, o ícone, a cor e as duas tags.
4. **Given** uma categoria usada por transações, **When** a pessoa tenta excluí-la, **Then** o
   sistema exige escolher outra categoria para receber essas transações ou deixá-las sem categoria.
5. **Given** uma tag digitada que ainda não existe, **When** a transação é salva, **Then** a tag é
   criada e passa a ser sugerida nos próximos lançamentos.

---

### User Story 4 - Controlar cartões de crédito (Priority: P4)

A pessoa cadastra seus cartões com limite, dia de fechamento e dia de vencimento, lança compras
neles e acompanha quanto do limite já foi usado e quanto está na fatura atual.

**Why this priority**: Cartão é onde boa parte dos gastos acontece, mas tem regras próprias de ciclo
e limite; pode chegar depois do fluxo básico de contas.

**Independent Test**: Cadastrar um cartão com limite de R$ 5.000,00, lançar compras antes e depois
do dia de fechamento e conferir em qual fatura cada uma cai e o limite disponível.

**Acceptance Scenarios**:

1. **Given** uma pessoa autenticada, **When** ela cadastra um cartão com nome, limite, dia de
   fechamento e dia de vencimento, **Then** o cartão aparece na lista com limite disponível igual ao
   limite total.
2. **Given** um cartão que fecha no dia 5, **When** a pessoa lança uma compra no dia 4, **Then** a
   compra entra na fatura que fecha no dia 5 daquele mês.
3. **Given** o mesmo cartão, **When** a pessoa lança uma compra no dia 6, **Then** a compra entra na
   fatura do mês seguinte.
4. **Given** um cartão com R$ 1.200,00 em compras em aberto, **When** a pessoa abre o cartão,
   **Then** vê o limite disponível reduzido em R$ 1.200,00 e o total da fatura atual.
5. **Given** uma compra no cartão, **When** ela é lançada, **Then** o saldo das contas não muda.
6. **Given** uma fatura fechada de R$ 1.200,00, **When** a pessoa registra o pagamento a partir de
   uma conta, **Then** o saldo da conta cai R$ 1.200,00, a fatura passa a constar como paga e o
   limite disponível é liberado nesse valor.
7. **Given** um pagamento menor que o total da fatura, **When** registrado, **Then** a fatura consta
   como parcialmente paga, com o valor restante visível, e só o valor pago é liberado do limite.
8. **Given** um cartão com limite de R$ 5.000,00, **When** a pessoa lança uma compra de R$ 1.200,00
   em 3 parcelas, **Then** são geradas três parcelas de R$ 400,00, uma em cada uma das três faturas
   seguintes a partir da data da compra, e o limite disponível cai R$ 1.200,00 de imediato.
9. **Given** uma compra parcelada, **When** a pessoa a edita ou exclui, **Then** todas as parcelas
   são atualizadas ou excluídas juntas.

---

### User Story 5 - Encontrar transações (Priority: P5)

A pessoa procura transações pela descrição e combina filtros de período, conta ou cartão,
categoria, tag e tipo (receita ou despesa), vendo o total do que foi encontrado.

**Why this priority**: Vira essencial conforme o histórico cresce, mas só depois que há volume de
lançamentos.

**Independent Test**: Com algumas dezenas de transações variadas, buscar "mercado" filtrando por um
mês e uma categoria e conferir que só as transações correspondentes aparecem, com o total correto.

**Acceptance Scenarios**:

1. **Given** transações com descrições variadas, **When** a pessoa busca "mercado", **Then** vê só
   as que contêm o termo na descrição, sem diferenciar maiúsculas, minúsculas ou acentos.
2. **Given** transações de vários meses, **When** a pessoa filtra por um período, **Then** vê só as
   transações com data dentro do período.
3. **Given** filtros de conta, categoria, tag e tipo combinados, **When** aplicados, **Then** a lista
   mostra só as transações que atendem a todos e o total de receitas e despesas do resultado.
4. **Given** um filtro por categoria-mãe, **When** aplicado, **Then** as transações das suas
   subcategorias também aparecem.
5. **Given** filtros sem nenhum resultado, **When** aplicados, **Then** a lista mostra um estado
   vazio com a opção de limpar os filtros.

---

### User Story 6 - Ver o dashboard com dados reais (Priority: P6)

Ao entrar, a pessoa vê no dashboard o saldo consolidado, as receitas e despesas do mês, os gastos
por categoria, as despesas por projeto (tag) e as últimas movimentações, calculados a partir dos
seus lançamentos. O bloco de evolução mensal continua no estado vazio até a Fase 4 (Insights).

**Why this priority**: Fecha o ciclo da Fase 1, que montou os blocos vazios, mas só faz sentido
depois que contas, transações e categorias existem.

**Independent Test**: Com contas e transações do mês corrente e do anterior, abrir o dashboard e
conferir cada bloco contra a soma manual dos lançamentos do mês corrente.

**Acceptance Scenarios**:

1. **Given** duas contas ativas, **When** a pessoa abre o dashboard, **Then** o saldo consolidado é
   igual à soma dos saldos atuais dessas contas.
2. **Given** receitas e despesas no mês corrente e no anterior, **When** o dashboard é aberto,
   **Then** os blocos de receitas e despesas do mês mostram só os totais do mês corrente, incluindo
   compras no cartão e excluindo pagamentos de fatura.
3. **Given** despesas do mês em três categorias, **When** o dashboard é aberto, **Then** o bloco de
   gastos por categoria mostra o total de cada categoria-mãe, somando suas subcategorias.
4. **Given** despesas do mês com tags, **When** o dashboard é aberto, **Then** o bloco de despesas
   por projeto mostra o total por tag.
5. **Given** transações recentes, **When** o dashboard é aberto, **Then** o bloco de últimas
   movimentações lista as mais recentes com link para cada uma.
6. **Given** uma pessoa sem lançamentos, **When** abre o dashboard, **Then** cada bloco mantém o
   estado vazio explicativo da Fase 1.

---

### Edge Cases

- Uma conta pode ficar com saldo negativo (cheque especial); o sistema mostra o valor negativo sem
  bloquear o lançamento.
- Uma compra que ultrapassa o limite disponível do cartão é aceita, e o cartão passa a indicar que o
  limite foi excedido.
- Dia de fechamento ou vencimento 29, 30 ou 31 em meses mais curtos cai no último dia do mês.
- Uma transação com data futura é aceita e aparece no histórico, mas só afeta o saldo atual a partir
  da sua data.
- Editar o saldo inicial de uma conta recalcula o saldo atual sem alterar as transações.
- Uma subcategoria não pode ter subcategorias próprias (hierarquia de dois níveis).
- Arquivar um cartão com compras em aberto é permitido; as compras permanecem no histórico.
- Valores aceitam centavos e são exibidos no formato brasileiro (R$ 1.234,56).
- Nomes repetidos de conta, cartão ou categoria (no mesmo nível) para a mesma pessoa são recusados.

## Requirements *(mandatory)*

### Functional Requirements

**Contas**

- **FR-001**: Users MUST be able to criar, editar, arquivar e excluir contas, informando nome, tipo
  (conta bancária ou carteira) e saldo inicial.
- **FR-002**: O sistema MUST calcular o saldo atual de cada conta como saldo inicial mais receitas
  menos despesas lançadas nela até a data de hoje.
- **FR-003**: O sistema MUST exibir o saldo total das contas ativas.
- **FR-004**: O sistema MUST permitir excluir uma conta apenas se ela não tiver transações; contas
  com transações só podem ser arquivadas.
- **FR-005**: Contas arquivadas MUST deixar de aparecer nas listas de seleção e no saldo total,
  preservando suas transações no histórico, e MUST poder ser reativadas.

**Cartões**

- **FR-006**: Users MUST be able to criar, editar e arquivar cartões, informando nome, limite total,
  dia de fechamento e dia de vencimento (1 a 31).
- **FR-007**: O sistema MUST atribuir cada compra no cartão à fatura correta: compras até o dia de
  fechamento entram na fatura daquele mês; compras após o fechamento entram na do mês seguinte.
- **FR-008**: O sistema MUST exibir, para cada cartão, o limite disponível e o total da fatura
  atual.
- **FR-009**: Compras no cartão MUST NOT alterar o saldo das contas.
- **FR-010**: Users MUST be able to registrar o pagamento total ou parcial de uma fatura a partir
  de uma conta; o pagamento MUST debitar a conta, liberar o limite no valor pago e atualizar a
  situação da fatura (aberta, fechada, parcialmente paga, paga).
- **FR-011**: Pagamentos de fatura MUST NOT ser contados como despesa nos totais e no dashboard,
  pois as compras do cartão já foram contadas.
- **FR-012**: Users MUST be able to lançar uma compra no cartão em 2 a 24 parcelas; o sistema MUST
  dividir o valor em parcelas iguais (a diferença de centavos fica na primeira), atribuir cada
  parcela a uma fatura consecutiva e reduzir o limite disponível pelo valor total no ato da compra.
- **FR-013**: Editar ou excluir uma compra parcelada MUST afetar todas as suas parcelas.

**Categorias e tags**

- **FR-014**: Users MUST be able to criar, editar e excluir categorias com nome, tipo (receita ou
  despesa), ícone e cor, e subcategorias dentro de uma categoria.
- **FR-015**: O sistema MUST criar, no primeiro acesso de cada pessoa, um conjunto inicial de
  categorias comuns, editáveis e removíveis.
- **FR-016**: Ao excluir uma categoria em uso, o sistema MUST exigir que a pessoa escolha uma
  categoria de destino para as transações ou as deixe sem categoria.
- **FR-017**: Users MUST be able to atribuir zero ou mais tags a uma transação; tags novas MUST ser
  criadas ao salvar e sugeridas nos lançamentos seguintes.

**Transações**

- **FR-018**: Users MUST be able to criar, editar e excluir transações com tipo (receita ou
  despesa), valor positivo, data, descrição, e exatamente um destino: uma conta ou um cartão.
- **FR-019**: Users MUST be able to informar, opcionalmente, categoria, tags e observações em cada
  transação.
- **FR-020**: Toda transação MUST registrar sua origem; lançamentos pela interface MUST ter origem
  "manual", e o conjunto de origens MUST aceitar novos valores no futuro (importação, Telegram, Open
  Finance) sem mudar o significado das existentes.
- **FR-021**: Criar, editar ou excluir uma transação MUST refletir imediatamente no saldo da conta
  ou no limite e fatura do cartão envolvidos.

**Pesquisa e filtros**

- **FR-022**: Users MUST be able to buscar transações por termo na descrição, sem diferenciar
  maiúsculas, minúsculas e acentos.
- **FR-023**: Users MUST be able to filtrar transações por período, conta ou cartão, categoria
  (incluindo suas subcategorias), tag e tipo, combinando filtros entre si e com a busca.
- **FR-024**: A lista de transações MUST ser ordenada da mais recente para a mais antiga, paginada,
  e exibir o total de receitas e despesas do resultado filtrado.

**Dashboard**

- **FR-025**: O dashboard MUST mostrar dados reais nos blocos de saldo consolidado, receitas do
  mês, despesas do mês, gastos por categoria, despesas por projeto (por tag) e últimas
  movimentações; o bloco de evolução mensal MUST permanecer no estado vazio até a Fase 4.
- **FR-026**: Os totais do mês MUST considerar a data de cada transação (ou parcela) dentro do mês
  corrente no fuso `America/Sao_Paulo`.

**Privacidade**

- **FR-027**: Contas, cartões, categorias, tags e transações MUST ser visíveis e alteráveis apenas
  pela pessoa que os criou; tentativas de acessar registros de outra pessoa MUST responder como se o
  registro não existisse.
- **FR-028**: Valores, descrições e observações de transações MUST NOT aparecer em logs, relatórios
  de erro ou mensagens de erro.

### Key Entities

- **Conta**: lugar onde o dinheiro fica (conta bancária ou carteira). Tem nome, tipo, saldo inicial,
  situação (ativa ou arquivada) e pertence a uma pessoa. O saldo atual é derivado das transações.
- **Cartão**: cartão de crédito com nome, limite total, dia de fechamento, dia de vencimento e
  situação. Pertence a uma pessoa.
- **Fatura**: o ciclo de um cartão entre dois fechamentos, com data de fechamento, data de
  vencimento, total das compras e parcelas do período, valor pago e situação.
- **Pagamento de fatura**: quitação total ou parcial de uma fatura, com valor, data e a conta de
  onde saiu o dinheiro.
- **Compra parcelada**: compra no cartão dividida em parcelas, cada uma ligada a uma fatura; as
  parcelas compartilham descrição, categoria e tags da compra original.
- **Categoria**: classificação com nome, tipo (receita ou despesa), ícone e cor; pode ter uma
  categoria-mãe, formando no máximo dois níveis.
- **Tag**: rótulo livre, único por pessoa, usado para agrupar transações transversalmente (por
  exemplo, um projeto ou viagem).
- **Transação**: um movimento de dinheiro com tipo, valor, data, descrição, observações, origem,
  uma conta ou um cartão, uma categoria opcional e zero ou mais tags.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Uma pessoa consegue lançar uma despesa comum (valor, descrição, conta e categoria) em
  menos de 30 segundos.
- **SC-002**: Para qualquer conta, o saldo exibido é igual ao saldo inicial somado às receitas e
  subtraído das despesas, sem diferença de um centavo, em 100% dos casos verificados.
- **SC-003**: Com 5.000 transações cadastradas, buscas e filtros devolvem o resultado em menos de
  1 segundo na percepção da pessoa.
- **SC-004**: 100% das compras lançadas em um cartão caem na fatura correta em relação ao dia de
  fechamento, inclusive em meses com menos de 31 dias.
- **SC-005**: Nenhuma tentativa de acessar conta, cartão, categoria ou transação de outra pessoa
  devolve dados dela.

## Assumptions

- O SIMI segue de uso individual: cada pessoa vê apenas os próprios dados (docs/PRD.md §10).
- A moeda é o Real; não há contas em moeda estrangeira nem conversão de câmbio nesta fase.
- O saldo atual considera só transações com data até hoje; lançamentos futuros aparecem no
  histórico, mas não no saldo atual.
- O conjunto inicial de categorias segue categorias brasileiras comuns (por exemplo, Alimentação,
  Moradia, Transporte, Saúde, Lazer, Salário) e é só um ponto de partida.
- "Despesas por projeto" do PRD §9 é atendida por tags: uma tag representa um projeto, viagem ou
  reforma, sem uma entidade "projeto" separada.
- O campo de origem existe desde já para que as Fases 3 e 5 (importação, Telegram) reaproveitem o
  mesmo modelo de transação sem migração de significado.
- Regras de categorização automática, embeddings, busca semântica, importação de PDF/CSV,
  reconciliação de duplicidade e assistente conversacional estão fora desta fase (Fases 3 a 5).
- Transferências entre contas não fazem parte desta fase; mover dinheiro entre contas é registrado
  como uma despesa numa conta e uma receita na outra, e por isso aparece nos totais de receitas e
  despesas do mês até que um tipo próprio de transferência seja especificado.
- Compras parceladas com juros, antecipação de parcelas e estorno parcial estão fora desta fase.

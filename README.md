# Teste técnico: estágio em Dados no budd

Este teste tem duas partes. Na primeira, você constrói **o seu próprio modelo** para prever quem vai usar uma promoção. Na segunda, usa essas previsões para montar o **plano de promoções mais barato** que ainda cumpra uma meta. Há ainda uma **Parte 3 bônus**, opcional, sobre trazer para o budd as vendas que hoje acontecem fora dele.

> Todos os dados deste repositório são **fictícios**: foram gerados para o teste, no formato do sistema real. Nenhum cliente, bar ou valor é real.

## Sobre o estágio

**Modalidade: 100% remoto.**

| Etapa | Duração | O que acontece |
|---|---|---|
| 1º período | 3 meses | Estágio **não remunerado** |
| Avaliação | Ao fim do 1º período | Um teste para seguir no programa |
| 2º período | Mais 3 meses | Estágio **não remunerado** |
| Após 6 meses | Ao fim do 2º período | O estagiário recebe uma **proposta de vesting** (participação no budd) |

## O contexto

O **budd** é um app de bares, restaurantes e eventos. O cliente coloca saldo na carteira, compra pelo app e retira o pedido no balcão com um QR code.

O budd faz **promoções por cliente**: um cliente ganha um produto, como uma cerveja, um drink ou um ingresso, e vai até o estabelecimento retirar.

- **O budd só paga o produto quando o cliente retira.** Nesse momento, o budd paga ao estabelecimento o preço do cardápio.
- **Cada promoção enviada custa R$ 1,00**, que é a mensagem que avisa o cliente. Esse valor é pago mesmo que ele não retire.

## O problema

Temos **50 estabelecimentos** (bares, restaurantes e produtoras de eventos) e **485 clientes ativos**. O budd quer que **cada um dos 50 estabelecimentos receba, no mínimo, 20 clientes** por meio das promoções, **gastando o mínimo de dinheiro possível**.

Como nem todo cliente vai retirar, a meta usa **clientes esperados**. Um estabelecimento recebe a soma das chances de retirada das promoções enviadas para ele.

> Exemplo: 40 promoções com 50% de chance cada uma dão **20 clientes esperados**.

## Parte 1: modelo de previsão (o seu modelo)

Use `dados/historico_promocoes.csv` (5.600 promoções enviadas de junho a outubro de 2026, com a coluna `retirou`) para treinar **um modelo próprio** que estime a **chance de um cliente retirar uma promoção**.

1. Você pode usar qualquer técnica que treine com estes dados: regressão logística, árvores, gradient boosting, redes neurais, etc.
   - **Não vale** usar modelos prontos de terceiros, como uma API de IA generativa, para fazer as previsões.
2. Crie as variáveis que achar úteis. Os cadastros de clientes, estabelecimentos e cardápio podem ser cruzados com o histórico.
3. Preveja a chance de retirada de cada promoção de `dados/pares_teste.csv`, que são as 1.400 promoções seguintes, do fim de outubro e de novembro de 2026, **sem** a resposta. Nós temos a resposta e vamos medir:
   - o quanto o seu modelo **separa** quem retira de quem não retira (AUC);
   - o quanto as chances são **bem calibradas** (Brier/log-loss). Se o modelo diz 30%, cerca de 30% deveriam retirar.

**Previsibilidade:** além da chance de cada promoção, diga **quantos clientes você espera que cada estabelecimento realmente receba** com o seu plano, com um intervalo, por exemplo "entre 16 e 24 com 90% de confiança". Diga também em quantos estabelecimentos existe risco de não chegar a 20.

## Parte 2: plano de promoções de menor custo

Monte o plano: quais clientes recebem promoção de quais estabelecimentos, e com qual produto.

**Regras (obrigatórias):**

| # | Regra |
|---|---|
| 1 | Cada um dos 50 estabelecimentos precisa de **no mínimo 20 clientes esperados**, somando as chances previstas pelo **seu** modelo. |
| 2 | Cada cliente recebe **no máximo 5 promoções** no total. |
| 3 | Cada cliente recebe **no máximo 1 promoção de cada estabelecimento**. |
| 4 | Só vale promoção de estabelecimento a **até 5 km** do local habitual do cliente. Use a distância em linha reta (fórmula de haversine), com as coordenadas dos arquivos. |
| 5 | O produto tem que ser do **cardápio do próprio estabelecimento** e ter `elegivel_promocao = 1`. |

**Objetivo:** minimizar o **custo esperado**:

```
custo esperado = Σ (chance de retirada × preço do produto)  +  R$ 1,00 × número de promoções enviadas
```

> Dica: a solução óbvia é mandar sempre o produto mais barato para quem tem mais chance. Confira se ela cumpre a meta nos 50 estabelecimentos. Os clientes são disputados por estabelecimentos vizinhos.

## Parte 3 (bônus, opcional): trazer para o budd a venda que hoje acontece fora dele

Os estabelecimentos usam o budd também para **registrar** vendas que o cliente paga direto a eles, na mesa ou no caixa, por Pix, cartão ou dinheiro. Essas vendas aparecem no sistema, mas **o budd não ganha nada com elas**. Só ganha quando o pagamento passa pelo app (saldo do budd) ou pelo site (ingresso).

O arquivo `dados/vendas_mensais.csv` tem as vendas de cada estabelecimento, mês a mês, separadas por canal e forma de pagamento.

Responda, com números:

1. Hoje, **quanto do volume passa pelo budd** e quanto fica fora? Como isso varia entre os estabelecimentos e ao longo dos meses?
2. **O que explica** um estabelecimento ter mais vendas pelo budd que outro? Cruze com os outros arquivos.
3. As **promoções** do histórico parecem ajudar a trazer vendas para o budd? Explique como você separou o efeito delas de outras causas.
4. Quais **10 estabelecimentos** você priorizaria para converter venda de fora em venda pelo budd, e por quê? Como você usaria o plano da Parte 2 para isso?

Entregue as respostas no relatório (pode ter gráficos). O bônus **soma até 15 pontos** além da nota das Partes 1 e 2: responder bem a Parte 3 ajuda, e não responder não tira ponto.

## Os dados (`dados/`)

| Arquivo | Linhas | O que tem |
|---|---|---|
| `estabelecimentos.csv` | 50 | `estabelecimento_id`, `nome`, `tipo` (bar, restaurante, produtora), `bairro`, `latitude`, `longitude`, `nota_media` |
| `cardapio.csv` | 339 | `produto_id`, `estabelecimento_id`, `nome`, `categoria`, `preco_centavos`, `elegivel_promocao` (1 = pode ser promoção) |
| `clientes.csv` | 485 | `cliente_id`, `bairro`, `latitude`/`longitude` (local habitual, arredondado), `faixa_etaria`, `dias_desde_cadastro`, `compras_90d`, `gasto_medio_centavos`, `categoria_favorita`, `notificacoes_ativas` |
| `historico_promocoes.csv` | 5.600 | `promocao_id`, `mes`, `cliente_id`, `estabelecimento_id`, `produto_id`, `distancia_km`, `retirou` (1 = retirou) |
| `pares_teste.csv` | 1.400 | Mesmas colunas, **sem** `retirou`: é o que você prevê |
| `vendas_mensais.csv` | 1.972 | Parte 3: `mes`, `estabelecimento_id`, `canal` (`app_budd`, `site_budd` = pelo budd; `mesa`, `caixa` = fora do budd), `forma_pagamento` (`saldo_budd`, `pix_budd`, `pix_direto`, `cartao`, `dinheiro`), `pedidos`, `valor_centavos` |

Valores em dinheiro estão em **centavos** (`1550` = R$ 15,50).

## O que entregar

Crie um repositório **seu** (não abra pull request aqui) com:

1. **`entregas/previsoes_teste.csv`**: colunas `promocao_id,chance_retirada`, uma linha para cada promoção de `pares_teste.csv`, com a chance entre 0 e 1.
2. **`entregas/plano.csv`**: colunas `cliente_id,estabelecimento_id,produto_id,chance_retirada`, uma linha por promoção, com a chance prevista pelo seu modelo.
3. **O código** (notebook ou scripts) que gera os dois arquivos do zero, com instruções de como rodar.
4. **Um relatório curto** (até 2 páginas, pode ser no próprio README) explicando:
   - como o modelo foi construído e avaliado (validação, variáveis mais importantes, calibração);
   - como o plano foi montado e por que é barato;
   - o custo esperado total, e quanto custaria a solução "óbvia" para comparar;
   - a previsão de quantos clientes cada estabelecimento vai receber de verdade e os riscos;
   - o que você faria com mais tempo ou mais dados.

Antes de enviar, rode o validador (só precisa de Python 3, sem instalar nada):

```bash
python validar.py
```

Ele confere o formato das previsões e todas as regras do plano, e mostra o custo esperado com as suas chances.

## Como avaliamos

| Critério | Peso |
|---|---|
| Qualidade do modelo nos pares de teste (AUC e calibração) | 30% |
| Plano válido e custo esperado, recalculado com as chances **verdadeiras** | 30% |
| Previsibilidade: o quanto as suas previsões de clientes por estabelecimento acertam | 15% |
| Clareza do código e do relatório (decisões, premissas, limitações) | 25% |
| **Bônus**: Parte 3 | até +15 pontos |

Um plano que só fecha a meta porque o modelo exagera as chances vai mal na avaliação com as chances verdadeiras: **calibração importa**.

**Prazo:** 7 dias a partir do recebimento. Dúvidas: abra uma *issue* neste repositório.

Boa sorte! 🍻

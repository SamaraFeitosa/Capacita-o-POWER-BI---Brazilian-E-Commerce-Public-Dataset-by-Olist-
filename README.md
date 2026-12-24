# 📊 Dashboard Comercial - Análise de Vendas, Logística e Produtos (Olist)

Projeto completo de Business Intelligence desenvolvido no **Power BI**, focado em análise de performance comercial, utilizando o conjunto de dados público de e-commerce da **Olist**.

## 🗂️ Dataset e Fonte dos Dados

Devido ao tamanho da base original, os dados não estão armazenados diretamente neste repositório. Você pode baixar o conjunto completo de arquivos `.csv` diretamente pelo Kaggle:

* **Base de dados:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
* **Período analisado:** 2016 a 2018.
* **Principais tabelas utilizadas:** `olist_orders_dataset`, `olist_order_items_dataset`, `olist_products_dataset`, `olist_customers_dataset`.

Obs.: Foram analisados apenas quatro tabelas do projeto original do dataset. 

## 🎯 Perguntas de Negócio

O projeto foi estruturado para responder às seguintes perguntas estratégicas:

1. Qual é o volume total de pedidos, clientes ativos, ticket médio e faturamento líquido da operação?
2. Como o faturamento evoluiu ao longo do tempo (sazonalidade e crescimento)?
3. Qual é a proporção de pedidos por status e qual a taxa de cancelamento?
4. Quais são as **Top 10 categorias** de produtos mais vendidas?
5. Como o faturamento está distribuído pelos estados brasileiros?

## 🚀 Fases do Processo de Criação

1. **Coleta de Dados:** Download da base pública da Olist no Kaggle e importação das tabelas para o Power BI.
2. **Limpeza e Tratamento:** No Power Query, os status dos pedidos foram traduzidos para o português e a coluna de data de compra (`order_purchase_timestamp`) foi corrigida de texto para data.
3. **Modelagem:** Organização das tabelas, ligando a tabela principal de vendas à `dCalendario` e às demais dimensões.
4. **Criação de Métricas (DAX):** Desenvolvimento das fórmulas para calcular os principais indicadores (Faturamento, Pedidos, Clientes, Ticket Médio e Cancelamentos).
5. **Visualização e Design:** Construção dos cartões, filtros e gráficos com foco em limpeza visual, boa leitura e storytelling de dados.
6. **Análise e Conclusão:** Interpretação dos resultados obtidos para responder às perguntas de negócio e apontar melhorias futuras.


##  Storytelling (ENTENDENDO O DASHBOARD)

O que o Dahsbord comunica?

<img width="923" height="525" alt="image" src="https://github.com/user-attachments/assets/f05896c1-ec29-4cf6-bc23-b8c363e03f5e" />

No Dashboard foi aplicado Cards com resultados principais para vizualização rápida e prática. O filtro ajuda a aplicar parâmetros específicos nos gráficos.

Foram gerados quatro gráficos principais:

1. **Evolução do Faturamento no Tempo (Gráfico de Linhas):** Mostra a variação mensal do faturamento líquido ao longo do período analisado, destacando a sazonalidade e o crescimento.
2. **Proporção de Pedidos por Status (Gráfico de Rosca):** Exibe a divisão percentual dos pedidos entre entregues, enviados, cancelados e demais status.
3. **Top 10 Categorias Mais Vendidas (Gráfico de Barras Horizontais):** Apresenta o ranking das dez categorias com maior volume de produtos vendidos.
4. **Faturamento por Estado (Treemap):** Ilustra a concentração geográfica da receita pelo Brasil, facilitando a comparação entre os estados.


## 💡 Storytelling e Conclusão

Com esses dados, podemos ver que a operação da Olist apresentou um crescimento significativo a partir de 2017, movimentando **R$ 13,59 Mi** em **99 mil pedidos** (Ticket Médio de **R$ 136,68**), com alta eficiência logística (**97,02%** dos pedidos entregues e baixa taxa de cancelamento). Também fica claro que o faturamento se concentra fortemente no Sudeste e Sul — liderados por **São Paulo (R$ 5,20 Mi)**, **Rio de Janeiro**, **Minas Gerais** e **Rio Grande do Sul** — e nas categorias de **Cama Mesa e Banho**, **Beleza e Saúde** e **Esporte e Lazer**. Na prática, o projeto reforçou o valor de tratar e modelar bem os dados antes de criar os gráficos (com o erro da modelagem os resultados podem ser alterados, algo que foi observado e corrigido durante a realização do projeto), sendo uma análise voltada ao prazo de entrega e avaliação dos clientes.






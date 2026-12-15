# Porsche | Sales Intelligence

Dashboard interativa de análise de desempenho comercial de veículos Porsche, desenvolvida em HTML, CSS e JavaScript, com foco em indicadores de vendas, receita, modelos, cidades e métodos de pagamento.

## 🔗 Acesso ao projeto

- **Dashboard publicada:** https://eventsmashing-ai.github.io/porsche_reviewinsidesales/
- **Repositório GitHub:** https://github.com/eventsmashing-ai/porsche_reviewinsidesales

## 1. Perguntas de negócio escolhidas

Foram definidas três perguntas principais para orientar a análise:

**1. Quais modelos Porsche apresentam maior desempenho em vendas?**

O objetivo é identificar os modelos com maior receita registrada e quantidade de vendas, permitindo compreender quais veículos possuem maior representatividade comercial.

**2. Qual método de pagamento aparece com maior frequência nas maiores vendas?**

A análise considera o quartil superior dos valores de venda (25% maiores valores), permitindo identificar os métodos de pagamento mais frequentes nas transações de maior valor.

**3. Em quais cidades o processo de venda demora mais?**

Essa pergunta foi proposta para investigar a eficiência comercial por localidade. Entretanto, a base não possui a data de abertura da oportunidade, apenas a data da venda. Por isso, não foi possível calcular o tempo de fechamento. Como análise alternativa, foi desenvolvido um ranking de receita por cidade.

## 2. Indicadores e KPIs

Foram implementados os seguintes indicadores:

- Total de vendas.
- Receita total.
- Ticket mediano.
- Modelo com maior receita.
- Receita acumulada por modelo.
- Desempenho comercial por cidade.
- Distribuição dos métodos de pagamento nas maiores vendas.

Os indicadores e gráficos são atualizados dinamicamente conforme os filtros selecionados.

### Filtros disponíveis

- Modelo Porsche.
- Cidade.
- Ano do veículo.
- Método de pagamento.

## 3. Prompt utilizado na criação da dashboard

### Prompt inicial

"Utilizando o recurso Canvas, desenvolva uma dashboard em HTML para análise de vendas da Porsche.

A dashboard deve apresentar filtros por modelo Porsche, cidade, ano do veículo e método de pagamento.

As perguntas de negócio são:
- Quais modelos Porsche apresentam maior desempenho em vendas?
- Qual método de pagamento aparece nas maiores vendas?
- Em quais cidades as vendas demoram mais para serem concluídas?

Utilize como referência visual o site oficial da Porsche Brasil, com um design minimalista, sofisticado, moderno e elegante."

### Evolução do prompt até a versão final

Durante o desenvolvimento, foram solicitadas melhorias para tornar a dashboard mais executiva e analítica.

A principal evolução foi a inclusão de indicadores no topo da página, especialmente:

- Total de vendas.
- Receita total.

Também foram acrescentados o ticket mediano e o modelo com maior receita, além da atualização dinâmica dos KPIs e gráficos conforme os filtros.

O layout foi refinado para apresentar uma identidade visual inspirada na Porsche, com contraste entre preto, branco e vermelho, tipografia elegante e organização dos indicadores.

## 4. Tratamento e preparação da base de dados

A base utilizada contém 100 registros e 8 campos, disponibilizados em uma aba identificada como `Sanitized`.

Antes da utilização na dashboard, foram considerados os seguintes aspectos de qualidade:

- A base utilizada já estava em formato sanitizado, com nomes de campos tratados.
- Os registros com datas inválidas foram identificados e representados como datas nulas no HTML.
- Foram identificadas 24 datas inválidas.
- Foram identificadas 17 datas posteriores a 14/12/2026.
- Foram identificados 7 registros com status de cancelamento.
- As vendas canceladas foram excluídas dos indicadores de vendas e receita.
- Os valores monetários foram mantidos sem símbolo de moeda, pois a unidade monetária não estava informada.
- Não foram preenchidas artificialmente as datas ausentes.
- A ausência da data de abertura das oportunidades foi considerada uma limitação para a análise do ciclo de vendas.

A dashboard utiliza uma amostra sanitizada, não representando indicadores oficiais da Porsche Brasil.

## 5. Ferramentas utilizadas

O desenvolvimento contou

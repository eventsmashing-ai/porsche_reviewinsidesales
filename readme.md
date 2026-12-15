# Porsche | Sales Intelligence

Dashboard interativa para análise de desempenho comercial de veículos Porsche, desenvolvida em HTML, CSS e JavaScript.

## 🔗 Links do projeto

- **Dashboard online:** https://eventsmashing-ai.github.io/porsche_reviewinsidesales/
- **Repositório GitHub:** https://github.com/eventsmashing-ai/porsche_reviewinsidesales

## 1. Objetivo do projeto

Desenvolver uma dashboard interativa para analisar o desempenho comercial de vendas Porsche, facilitando a identificação de modelos com maior receita, métodos de pagamento mais frequentes e desempenho por cidade.

## 2. Perguntas de negócio

**1. Quais modelos Porsche apresentam maior receita?**

Identificar os modelos com maior participação na receita registrada e comparar seu desempenho comercial.

**2. Qual método de pagamento aparece com maior frequência nas maiores vendas?**

Analisar os métodos de pagamento utilizados nas 25% maiores transações.

**3. Como o desempenho comercial varia entre cidades?**

Comparar a receita registrada por cidade e identificar as localidades com maior participação nas vendas.

A análise de tempo de fechamento por cidade foi considerada, mas não pôde ser calculada porque a base não possui a data de abertura das oportunidades.

## 3. Indicadores e funcionalidades

A dashboard apresenta:

- Total de vendas.
- Receita total.
- Ticket mediano.
- Modelo com maior receita.
- Receita por modelo Porsche.
- Desempenho por cidade.
- Métodos de pagamento nas maiores vendas.

**Filtros interativos:**
- Modelo Porsche.
- Cidade.
- Ano do veículo.
- Método de pagamento.

Os indicadores e gráficos são atualizados conforme os filtros selecionados.

## 4. Prompt utilizado

### Prompt inicial

"Crie uma dashboard em HTML para análise de vendas da Porsche, utilizando filtros por modelo, cidade, ano do veículo e método de pagamento.

A dashboard deve responder:
- Quais modelos Porsche apresentam maior desempenho em vendas?
- Qual método de pagamento aparece com maior frequência nas maiores vendas?
- Como o desempenho comercial varia entre cidades?"

### Evolução até a versão final

Durante o desenvolvimento, foram acrescentadas melhorias para tornar a dashboard mais executiva e visualmente sofisticada.

As principais alterações foram:

- Inclusão dos indicadores de total de vendas e receita total.
- Inclusão do ticket mediano.
- Inclusão do modelo com maior receita.
- Criação de gráficos comparativos.
- Implementação de filtros dinâmicos.
- Refinamento visual inspirado na identidade da Porsche, utilizando preto, branco e vermelho.

## 5. Tratamento da base de dados

A base original utilizada possui 100 registros e 8 colunas, em uma aba chamada `Sanitized`.

Tratamentos e verificações realizados:

- Identificação de 24 registros sem data válida.
- Conversão das datas inválidas para valores nulos.
- Identificação de 17 datas posteriores a 14/12/2026.
- Identificação de 7 registros com status `Cancelled`.
- Exclusão das vendas canceladas dos indicadores de vendas e receita.
- Preservação dos demais campos para análise e filtragem.
- Não foram criadas datas artificialmente para preencher informações ausentes.

A base não informa a moeda dos valores financeiros. Por isso, a dashboard apresenta os valores sem atribuir uma moeda.

A base também não possui data de abertura das oportunidades, impossibilitando o cálculo do ciclo de vendas.

**Importante:** os dados são uma amostra sanitizada para fins educacionais e não representam resultados oficiais da Porsche.

## 6. Resultados da análise

Na visão inicial da dashboard:

| Indicador | Resultado |
|---|---:|
| Total de vendas | 93 |
| Receita total | 12,12 milhões |
| Ticket mediano | 119,9 mil |
| Modelo com maior receita | 911 Dakar |
| Receita do 911 Dakar | 810.600 |

## 7. Tecnologias e ferramentas utilizadas

- **ChatGPT com Canvas:** desenvolvimento e aprimoramento da dashboard.
- **HTML:** estrutura da aplicação.
- **CSS:** identidade visual e responsividade.
- **JavaScript:** filtros, cálculos e gráficos dinâmicos.
- **Git:** controle de versão.
- **GitHub:** armazenamento do código.
- **GitHub Pages:** publicação da dashboard.

Não foi utilizado agente com skill específico.

## 8. Evidências

### Dashboard completa

![Visão geral da dashboard Porsche](assets/dashboard-porsche.png)

### Exemplo de filtro aplicado — Porsche 911 Dakar

![Dashboard com filtro aplicado](assets/dashboard-filtro.png)

## 9. Estrutura do projeto

```text
porsche_reviewinsidesales/
│
├── index.html
├── README.md
│
└── assets/
    ├── dashboard-porsche.png
    └── dashboard-filtro.png
```

## 10. Publicação

O projeto foi publicado utilizando GitHub Pages, com a branch `main` e a pasta raiz do repositório.

**Acesse a dashboard:**

https://eventsmashing-ai.github.io/porsche_reviewinsidesales/

**Acesse o repositório:**

https://github.com/eventsmashing-ai/porsche_reviewinsidesales

---

Projeto desenvolvido para fins educacionais e de portfólio em análise de dados e Business Intelligence.

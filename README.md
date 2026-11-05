# Acontece no ICMC: Eventos e Palestras

## Sobre o projeto

Este projeto está sendo desenvolvido para a disciplina de **Visualização Computacional (SCC0252)**, do Instituto de Ciências Matemáticas e de Computação da Universidade de São Paulo (ICMC-USP).

A proposta é explorar os eventos e palestras divulgados pelo ICMC, buscando entender como essas atividades se distribuem entre diferentes áreas temáticas e ao longo do tempo.

Por meio de visualizações interativas, queremos identificar padrões na programação de acontecimentos, observar quais áreas concentram mais atividades e investigar como essa distribuição varia entre meses e anos.

## Questões de investigação

O projeto está organizado em torno de três perguntas principais:

**Q1 — Quais áreas temáticas concentram a maior quantidade de acontecimentos?**


**Q2 — Em quais períodos do ano ocorrem mais acontecimentos?**


**Q3 — Como a distribuição dos acontecimentos por área temática varia ao longo dos meses e anos?**

## Conjunto de dados
Os dados foram coletados diretamente dos e-mails de divulgação do ICMC. 

Os dados cobrem o período de 26 de abril de 2021 a 26 de outubro de 2026, somando 931 registros de acontecimentos.
## Tecnologias utilizadas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

- **Pandas:** leitura, organização, filtragem e agrupamento dos dados.
- **Plotly:** construção dos gráficos interativos.
- **Streamlit:** desenvolvimento da interface e implementação dos filtros.

## Como executar

Primeiro, crie e ative um ambiente virtual na raiz do projeto:

```bash
python -m venv .venv
source .venv/bin/activate
```

Em seguida, instale as dependências:

```bash
pip install -r requirements.txt
```

Para iniciar a aplicação, execute:

```bash
streamlit run app.py
```

A interface poderá ser acessada pelo navegador, normalmente no endereço `http://localhost:8501`.
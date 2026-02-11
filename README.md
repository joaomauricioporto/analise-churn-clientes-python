
_# Análise de Churn de Clientes com Python_

Este repositório contém uma análise detalhada sobre as causas do cancelamento de clientes (churn) em uma empresa de serviços. O projeto foi desenvolvido em Python, utilizando um Jupyter Notebook para demonstrar o processo de análise de dados, desde a limpeza e tratamento até a identificação de padrões e a proposição de estratégias para a redução da taxa de churn.

## Sobre o Projeto

O presente projeto foi desenvolvido para uma empresa com uma base de mais de 800 mil clientes, que observou um aumento significativo no número de clientes inativos. O objetivo principal é realizar uma análise exploratória dos dados para compreender os principais motivos que levam os clientes a cancelar seus serviços e, a partir disso, propor ações estratégicas para mitigar o problema e melhorar a retenção.

## Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas no desenvolvimento deste projeto:

- **Python:** Linguagem de programação principal para a análise de dados.
- **Pandas:** Biblioteca para manipulação e análise de dados em Python.
- **Plotly:** Biblioteca para criação de gráficos interativos e visualizações de dados.
- **Jupyter Notebook:** Ambiente de desenvolvimento interativo para a criação e compartilhamento de código, visualizações e texto.

## Estrutura do Repositório

O repositório está organizado da seguinte forma:

- **`data/`**: Contém o arquivo `cancelamentos_sample.csv`, que é a base de dados utilizada na análise.
- **`analise_churn.ipynb`**: Jupyter Notebook com todo o código da análise, desde a importação dos dados até a conclusão.
- **`requirements.txt`**: Arquivo com as dependências do projeto.

## Como Executar o Projeto

Para executar o projeto em seu ambiente local, siga os passos abaixo:

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/joaomauricioporto/analise-churn-clientes-python.git
   ```

2. **Navegue até o diretório do projeto:**
   ```bash
   cd analise-churn-clientes-python
   ```

3. **Crie e ative um ambiente virtual (opcional, mas recomendado):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Para Linux/macOS
   # venv\Scripts\activate  # Para Windows
   ```

4. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Inicie o Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

6. **Abra o notebook `analise_churn.ipynb` e execute as células.**

## Principais Insights

A análise dos dados revelou os seguintes padrões e fatores que mais influenciam o cancelamento de clientes:

- **Contratos Mensais:** Clientes com contratos mensais possuem uma taxa de cancelamento significativamente maior em comparação com clientes de contratos anuais ou trimestrais.
- **Ligações para o Call Center:** Um número elevado de ligações para o call center está diretamente correlacionado com uma maior probabilidade de churn. Clientes que entram em contato com o suporte mais de 3 vezes têm uma chance muito maior de cancelar o serviço.
- **Atraso no Pagamento:** Atrasos frequentes no pagamento também se mostraram um forte indicador de um futuro cancelamento.

## Recomendações

Com base nos insights gerados, as seguintes ações são recomendadas para reduzir a taxa de churn:

- **Incentivar Contratos de Longo Prazo:** Oferecer descontos ou benefícios para clientes que optarem por contratos anuais, visando aumentar a retenção.
- **Melhorar o Atendimento ao Cliente:** Implementar um sistema de alerta para a equipe de suporte quando um cliente atingir um determinado número de ligações (por exemplo, 3 ligações), permitindo uma abordagem proativa para resolver seus problemas.
- **Monitoramento de Atrasos no Pagamento:** Acompanhar de perto os clientes com histórico de atrasos no pagamento e oferecer soluções personalizadas, como planos de pagamento flexíveis, para evitar o cancelamento.

## Contribuição

Contribuições para o projeto são bem-vindas! Se você tiver sugestões de melhorias, novas análises ou correções, sinta-se à vontade para abrir uma *issue* ou enviar um *pull request*.

## Autor

- **João Maurício Porto** - [GitHub](https://github.com/joaomauricioporto)

🔑👞 Dashboard de Serviços – Chaveiro & Sapateiro

Este projeto foi desenvolvido para análise mensal dos serviços realizados pelo estabelecimento Chaveiro & Sapateiro, utilizando Python, Pandas, NumPy, Plotly e Streamlit.

O sistema lê dados de um arquivo Excel (relatorio_mensal.xlsx), padroniza serviços, calcula faturamento, gera métricas principais e exibe gráficos interativos em tempo real, permitindo análises rápidas e precisas pelo navegador.

🚀 Funcionalidades Principais
✔️ Carregamento e Processamento de Dados

Leitura automática da aba Table 1 do Excel.

Padronização de colunas:
Data, Serviço, Qtd.

Correção automática de nomes de serviços (NOME_PADRONIZADO).

Reajuste de demanda:
Serviço “Cópia de chave” recebe aumento automático de 20% na quantidade.

Cálculo de:

Preço por serviço

Valor total (Preço × Quantidade)

Dia da semana (Segunda a Domingo)

✔️ Filtros Interativos (Sidebar)

Seleção por tipo de serviço

Filtro de período (data inicial e final)

Atribuição automática de método de pagamento
(Pix, Crédito, Débito, Dinheiro)

✔️ Métricas Principais

Exibidas no topo do dashboard:

💰 Faturamento Total

📋 Quantidade de Serviços

🎯 Ticket Médio

📊 Gráficos Gerados
1️⃣ 📅 Faturamento por Dia

Gráfico de barras que mostra quanto foi faturado em cada data do período filtrado.
Permite visualizar dias mais lucrativos e sazonalidade semanal.

2️⃣ 💼 Faturamento por Tipo de Serviço

Gráfico horizontal ordenado dos serviços que mais geram receita — ideal para identificar quais atividades são mais rentáveis (chaves, restaurações, aberturas, etc.).

3️⃣ 💳 Distribuição por Tipo de Pagamento

Gráfico de pizza mostrando quanto do faturamento veio de Pix, débito, crédito ou dinheiro.

4️⃣ 🏆 Top 8 Serviços Mais Realizados

Gráfico horizontal listando os serviços mais executados (maior quantidade de atendimentos), útil para identificar demanda e ritmo de trabalho.

5️⃣ 📊 Faturamento Médio por Dia da Semana

Gráfico agrupado exibindo o quanto cada dia da semana gera em média, com divisão por tipo de serviço.
Ajuda a visualizar padrões como:

dias mais movimentados

tipos de serviços mais comuns em determinados dias

📦 Dependências

Instale os pacotes necessários:

pip install pandas plotly streamlit openpyxl

📂 Estrutura do Projeto
C:/chaveiro_dashboard/

├── relatorio_mensal.xlsx     # Arquivo Excel com os dados
├── main.py                   # Código principal (Streamlit)
└── imagens/                  # Pasta opcional para exportação de gráficos

▶️ Como Executar

Coloque relatorio_mensal.xlsx na pasta do projeto.

Salve o código como main.py.

Execute:

streamlit run main.py


O dashboard se abrirá automaticamente no navegador.

📘 Exemplos de Análises Possíveis

Identificar quais serviços trazem mais lucro.

Verificar dias mais fortes de faturamento.

Acompanhar tendências semanais.

Descobrir serviços que podem ser reajustados no preço.

Monitorar quais pagamentos são mais usados pelos clientes.

Observar padrões mensais de crescimento ou queda.

# 🏥 Dashboard Gerencial de Obstetrícia Hospitalar

## 📌 Objetivo
Este projeto apresenta um dashboard desenvolvido no Power BI para análise analítica e gerencial dos atendimentos realizados em um setor de Obstetrícia Hospitalar. O painel transforma dados operacionais brutos em indicadores estratégicos para auxiliar a coordenação e a direção hospitalar na tomada de decisões rápidas e baseadas em evidências.

---

## 💼 O Problema de Negócio
Em muitos cenários hospitalares, as informações de atendimentos obstétricos ficam fragmentadas em sistemas operacionais ou planilhas isoladas, dificultando o acompanhamento dos indicadores assistenciais. 

Este dashboard centraliza essas informações em uma única visão integrada para monitorar:
* **Volume assistencial:** Quantidade total de atendimentos.
* **Perfil das pacientes:** Distribuição por gênero e faixa etária (maiores e menores de idade).
* **Procedimentos:** Distribuição de partos normais, cesarianas, abortos e AMIU.
* **Triagem clínica:** Classificação de Risco pelo Protocolo de Manchester.
* **Sazonalidade:** Evolução mensal e fluxo diário de pacientes para dimensionamento de equipes.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Microsoft Excel:** Armazenamento inicial dos dados simulados.
* **Power BI Desktop:** Modelagem de dados e construção dos relatórios visuais.
* **Power Query:** Limpeza, tratamento e transformação das variáveis.
* **Linguagem DAX:** Criação de medidas calculadas e segmentação automatizada de faixas etárias.

---

## 📊 Estrutura do Dashboard
O relatório foi dividido em duas páginas estratégicas para facilitar a navegação:

### 📑 Página 1: Visão Mensal e Perfil dos Atendimentos
Focada em indicadores macro e comportamento temporal.
* **KPIs Principais:** Total de atendimentos (500), maiores de idade (384) e menores de 18 anos (116).
* **Análise Volumétrica:** Volume de Partos Normais (196) vs. Partos Cesarianos (170).
* **Segmentação Etária:** Gráfico de rosca evidenciando que menores de idade representam 23,2% do histórico.
* **Insight de Sazonalidade:** Identificação de picos notáveis de atendimentos de menores de idade nos meses de Janeiro e Junho.

### 📑 Página 2: Fluxo Diário e Classificação de Risco
Voltada ao acompanhamento operacional e dimensionamento de escalas.
* **Gráfico de Fluxo Diário:** Identificação dos dias da semana com maior gargalo e demanda de pacientes.
* **Gráfico Manchester:** Distribuição dos pacientes por gravidade clínica do atendimento.

---

## 🧪 Base de Dados
A análise utiliza uma base de dados simulada com registros de **2024 a 2026**. As principais variáveis tratadas incluem:
* Idade e sexo de nascimento da paciente.
* Tipo de procedimento (Parto Normal, Cesárea, Aborto ou AMIU).
* Classificação de Risco Manchester e Código CID.
* Unidade de Saúde e Profissional Responsável.

---

## 📸 Capturas de Tela do Projeto
#### Painel de Controle Analítico
![Dashboard Assistencial](imagens/Dashboard%20Assistencial%20–%20Obstetrícia%20Hospitalar.jpg)


#### Fluxo Diário e Risco (Página 2)
![Fluxo Diário e Risco](/imagens/FluxoDiarioEClassificacaoDeRisco.jpg)

---

## 🔗 Link do Painel Interativo
Você pode navegar pelo dashboard publicado e testar os filtros dinâmicos acessando o link abaixo:
👉 [Acesse o Dashboard no Power BI Web] (https://app.powerbi.com/view?r=eyJrIjoiMDUwZTU0MmUtZGUyNC00ZTQ0LTllNzEtZmE2MjdlMGI1YjI0IiwidCI6IjI1NDEyMGU3LTIwMTYtNDQxYy05ZmMyLWNlYWJlMGE2N2EzYSJ9)

---
*Nota: Este projeto foi desenvolvido exclusivamente para fins de estudo e demonstração de competências em Business Intelligence aplicadas à área da saúde. Os dados são fictícios.*

# MVP_Analise_de_dados_e_Boas_práticas

# HR Analytics: Job Change of Data Scientists — MVP Análise de Dados e Boas Práticas

Este repositório contém o projeto de análise exploratória e preparação de dados para o problema de rotatividade e intenção de transição de carreira de candidatos a Cientista de Dados. O projeto foi desenvolvido como MVP para a disciplina **Análise de dados e Boas práticas**.

* **Autor:** Rafael Martins de Oliveira
* **Matrícula:** 4052026000586
* **Ambiente principal:** Google Colab (Python 3.13)

---

## 📌 1. Definição do Problema e Contexto

### O Problema & Relevância
Uma empresa de Big Data e Ciência de Dados realiza treinamentos para capacitar profissionais e deseja identificar, dentre os inscritos, quais candidatos estão realmente buscando uma nova colocação no mercado (`target = 1`) e quais pretendem continuar em seus empregos atuais (`target = 0`).

Essa predição otimiza o pipeline de recrutamento da empresa, reduzindo custos operacionais e tempo de contratação de novos talentos.

### Unidade de Observação
Cada registro na base de dados representa **um candidato inscrito em um treinamento**, identificado unicamente por `enrollee_id`.

---

## 📊 2. Hipóteses Investigadas

* **H1 (Cidade):** Candidatos de cidades com menor Índice de Desenvolvimento Humano/Urbano (`city_development_index`) apresentam maior intenção de mudar de emprego.
* **H2 (Empresa Atual):** A intenção de mudança de emprego varia significativamente conforme o porte (`company_size`) e o tipo (`company_type`) da empresa atual (incluindo o comportamento de dados faltantes).
* **H3 (Treinamento):** O número de horas de treinamento concluídas (`training_hours`) difere substancialmente entre quem busca e quem não busca uma recolocação.

---

## 🛠️ 3. Decisões de Pré-processamento & Pipeline (Boas Práticas)

Para garantir a reprodutibilidade do projeto e **evitar o vazamento de dados (*data leakage*)**, o conjunto de dados foi dividido de forma estratificada (80% treino / 20% teste) antes de qualquer etapa de ajuste dos transformadores.

As seguintes decisões de engenharia de recursos foram tomadas com base em testes comparativos descritivos no conjunto de treino:

* **D1 (Dados Ausentes Categóricos):** Em vez de imputação por moda (que distorceria as proporções originais) ou descarte de linhas (que removeria até 53% dos dados), foi criada a categoria explícita `Nao_informado`. A ausência de dados corporativos provou carregar forte correlação com a busca por emprego.
* **D2 (Codificação de Ordinais de Texto):** Variáveis com ordem lógica textual como `experience` (22 níveis) e `last_new_job` (6 níveis) foram mapeadas para uma escala numérica ordinal ordenada, imputadas pela mediana em casos ausentes, acompanhadas de um indicador binário de ausência.
* **D3 (Alta Cardinalidade de Cidades):** A variável `city` (122 categorias) foi codificada utilizando **Target Encoding** regularizado via validação cruzada interna, compactando a informação em uma única dimensão de probabilidade suavizada sem inflar o dataset.
* **D4 (Assimetria em Horas de Treinamento):** A variável `training_hours`, altamente assimétrica à direita, passou por uma transformação logarítmica (`log1p`) e posterior escalonamento pelo `RobustScaler` (baseado em mediana e IQR), reduzindo o efeito de valores extremos sem a necessidade de descartar outliers legítimos.

---

## 📈 4. Principais Resultados e Conclusões

* **H1: Sustentada.** Candidatos que pretendem mudar de emprego tendem a residir em cidades com menor índice de desenvolvimento (Mediana de `0,74` contra `0,91` dos que desejam permanecer; Efeito médio/grande com Vargha-Delaney $A = 0,316$).
* **H2: Sustentada, mas concentrada na ausência.** A associação do porte e tipo de empresa com o alvo é moderada/forte, mas enfraquece consideravelmente ao remover os registros ausentes. Candidatos que não informaram o porte/tipo atual têm taxa de intenção de mudança de aproximadamente `40%`, sugerindo que este grupo pode estar desempregado.
* **H3: Não Sustentada.** A diferença de horas de treinamento concluídas entre os dois grupos foi insignificante na prática (Mediana de `46` horas para o alvo positivo contra `48` horas para o alvo negativo; Efeito desprezível com $A = 0,490$).

---

## 🗂️ 5. Estrutura do Repositório

* `aug_train.csv` (Obtido dinamicamente via API do Kagglehub - Licença CC0 1.0)
* `analise_e_boas_praticas_mvp.ipynb` (Notebook estruturado e comentado contendo o pipeline completo)
* `README.md` (Este documento)

## 🚀 Como reproduzir este projeto

1. Abra o notebook no Google Colab.
2. Execute as células sequencialmente.
3. O download dos dados originais ocorrerá de forma automatizada através do pacote `kagglehub`, dispensando configurações manuais de chaves do Kaggle.
```

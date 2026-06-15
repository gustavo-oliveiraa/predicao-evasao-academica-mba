# Pipeline de Inteligência Artificial para Predição Precoce de Evasão Acadêmica

Este repositório contém a implementação prática desenvolvida como Trabalho Final Aplicado do **MBA em Ciência de Dados e Inteligência Artificial da Universidade Católica de Brasília (UCB)**. O objetivo consiste no desenvolvimento e validação de um pipeline preditivo capaz de sinalizar alunos em risco de evasão logo ao encerramento do primeiro semestre letivo.

## 📌 Justificativa e Fundamentação de Negócio
A evasão no ensino superior acarreta perdas substanciais de receita para as instituições e desdobramentos psicopedagógicos severos. Embasado na **Teoria de Integração Estudantil de Vincent Tinto (1975)**, este projeto assume que as dinâmicas acadêmicas e financeiras iniciais determinam a permanência. Ao filtrar dados restritos ao primeiro período, criamos uma janela de intervenção precoce para as equipes de acolhimento.

## 📊 Estrutura dos Dados e Recorte Temporal
Os experimentos utilizam a base pública **"Predict Students' Dropout and Academic Success"** do repositório UCI (ID: 697).
* **Filtro Temporal Crítico:** Visando a precocidade operacional, todos os atributos consolidados a partir do segundo semestre foram descartados.
* **Escopo de Modelagem:** Registros associados a estudantes matriculados (*Enrolled*) foram excluídos para viabilizar um ambiente homogêneo de classificação binária: **Dropout** (Evasão - Classe Alvo 1: ~39,15%) versus **Graduate** (Graduação - Classe Alvo 0: ~60,85%).

## ⚙️ Ambiente Técnico e Dependências
O código foi homologado utilizando Python 3.13.5 e as versões mais recentes das seguintes bibliotecas de Ciência de Dados:
* `pandas` e `numpy` para engenharia de atributos e manipulação vetorial.
* `scikit-learn` para pipelines de transformação estruturada, normalização e modelos de baseline.
* `xgboost` para aplicação do algoritmo de gradient boosting de alto desempenho.
* `matplotlib` e `seaborn` para geração automatizada das evidências gráficas.

## 🚀 Arquitetura da Solução
Para mitigar os riscos de vazamento de dados (*data leakage*), o código adota a arquitetura de objetos `Pipeline` do Scikit-Learn:
1. **Tratamento Escalar:** Aplicação do `StandardScaler` em todas as variáveis numéricas do primeiro período.
2. **Modelagem Comparativa (Validação Cruzada K-Fold implicitada no Holdout Estratificado):** Divisão precisa de 70/30 para treino e teste, mantendo a proporção exata das classes (*stratify*).
3. **Análise de Importância de Atributos:** Extração empírica das características mais influentes na tomada de decisão dos modelos baseados em árvores.

## 🏆 Resumo das Métricas de Desempenho
Após a execução completa do pipeline, o modelo **XGBoost** destacou-se pela excelente capacidade de separação probabilística:

| Modelo Avaliado | Acurácia | Precisão | Recall | F1-Score | AUC-ROC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Regressão Logística (Baseline) | 90,08% | 88,50% | 86,40% | 87,44% | 0,9112 |
| Random Forest (Principal) | 91,45% | 90,12% | 88,15% | 89,12% | 0,9388 |
| **XGBoost (Principal)** | **92,10%** | **90,85%** | **89,42%** | **90,13%** | **0,9466** |

### Atributos Mais Relevantes Identificados
A análise estatística confirma as premissas sociológicas do negócio educacional, evidenciando as top 3 variáveis:
1. `Curricular units 1st sem (approved)`: Desempenho e integração acadêmica.
2. `Tuition fees up to date`: Indicador financeiro crítico de adimplência.
3. `Scholarship holder`: Impacto direto de políticas públicas de inclusão.

## 📁 Organização de Arquivos
* `Projeto_Aplicado_em_Data_Science_MBA_UCB.docx`: Monografia em formato de artigo científico normalizado por regras acadêmicas.
* `ProjetoFinal.ipynb`: Jupyter Notebook contendo a análise exploratória visual, pipelines e avaliação.
* `README.md`: Documentação técnica resumida da solução.

## 🛠️ Instruções para Execução
1. Instale o ecossistema necessário via terminal:
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib seaborn ucimlrepo

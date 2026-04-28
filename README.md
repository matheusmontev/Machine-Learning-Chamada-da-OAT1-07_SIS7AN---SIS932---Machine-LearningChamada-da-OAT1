# 🎬 OAT1 — Previsão de Sucesso de Bilheteria (FilmeFlix)

**Desafio #3** da OAT1 de Machine Learning Avançado (SIS7AN / SIS932).

O objetivo é prever se um filme será um **Blockbuster** ou um **Flop** com base em variáveis como orçamento, gênero, mês de lançamento, nota da crítica e presença de estrelas famosas, utilizando **Árvores de Decisão** e **Regressão Logística**.

## 👥 Integrantes

| Nome |
|------|
| Gustavo Azevedo Diniz |
| Matheus Silva do Monte |
| Alex Gabriel Alves Dos Santos |
| Gustavo Muniz dos Anjos |

## 📁 Estrutura do Projeto

```
├── OAT1_Desafio3_Sucesso_Bilheteria.ipynb   # Notebook principal (código + análise)
├── filme_flix_sucesso.csv                    # Dataset gerado (1500 filmes)
├── arvore_decisao.png                       # Visualização gráfica da árvore
├── documentação do projeto/
│   ├── oat1-Completo-Final.pdf              # Enunciado da OAT1
│   └── 🚀 Guia de Sobrevivência_ ML.pdf     # Material complementar do professor
└── README.md
```

## 🔬 O que o Notebook cobre

O notebook segue os **4 critérios de avaliação** definidos pelo professor:

1. **Análise Exploratória (EDA) — 20%**
   - Correlação entre orçamento e sucesso
   - Validação da hipótese de que filmes de Julho e Dezembro vendem mais
   - Ranking de gêneros por taxa de sucesso

2. **Tratamento de Atributos — 30%**
   - One-Hot Encoding na coluna `Genero`
   - Normalização do `Orcamento_M` com `StandardScaler`
   - Pipeline organizado com split treino/teste (80/20)

3. **Modelagem e Visualização da Árvore — 30%**
   - Árvore de Decisão otimizada com `GridSearchCV` (profundidade, critério, min_samples)
   - Regressão Logística como modelo de comparação
   - Gráfico visual da árvore com os critérios de decisão

4. **Matriz de Confusão e Diagnóstico — 20%**
   - Matrizes de confusão lado a lado para os dois modelos
   - Análise do custo do Falso Positivo no contexto de negócio
   - `classification_report` completo com Precision, Recall e F1-Score

Ao final, as duas perguntas do **Anexo Final** são respondidas: defesa do modelo contra resultados absurdos e insights de negócio sobre sazonalidade e investimento.

## 🛠️ Tecnologias

- Python 3.12
- Pandas / NumPy
- Scikit-learn (DecisionTree, LogisticRegression, GridSearchCV)
- Matplotlib / Seaborn

## ▶️ Como Executar

1. Instale as dependências:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```

2. Abra o notebook:
   ```bash
   jupyter notebook OAT1_Desafio3_Sucesso_Bilheteria.ipynb
   ```

3. Execute todas as células em ordem — o dataset `filme_flix_sucesso.csv` é gerado automaticamente na primeira execução.
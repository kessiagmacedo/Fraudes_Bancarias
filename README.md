# Detecção de Fraudes em Cartão de Crédito

Projeto final do curso de Ciência de Dados da **EBAC**.
Autora: **Kessia G. de Macedo**

Este projeto constrói um modelo de machine learning para identificar transações fraudulentas de cartão de crédito em uma base com desbalanceamento extremo: apenas **0,17%** das transações são fraudes.

📊 **Apresentação:** [PDF](apresentacao/Apresentacao_Fraudes_Bancarias.pdf) · [PowerPoint](apresentacao/Apresentacao_Fraudes_Bancarias.pptx)
📓 **Notebook:** [Fraude_Banco.ipynb](Fraude_Banco.ipynb)

---

## Principais resultados

O modelo escolhido foi o **XGBoost com `scale_pos_weight`**, avaliado em um conjunto de teste com 56.746 transações (95 fraudes):

| Modelo | Precisão | Recall | F1 | AUC-PR | Fraudes perdidas | Clientes bloqueados |
|---|---|---|---|---|---|---|
| Regressão Logística + SMOTE | 0,053 | 0,874 | 0,100 | 0,676 | 12 | 1.482 |
| XGBoost + SMOTE | 0,792 | 0,800 | 0,796 | 0,815 | 19 | 20 |
| **XGBoost + scale_pos_weight** | **0,936** | **0,768** | **0,844** | **0,822** | **22** | **5** |

Das transações que o modelo marca como fraude, 93,6% são fraudes reais, e só 5 clientes honestos foram bloqueados por engano em todo o teste. A Regressão Logística pega um pouco mais de fraudes, mas bloquearia cerca de 1.500 clientes legítimos, o que seria inviável na prática.

## Os dados

A base contém **284.807 transações** de cartões europeus, feitas ao longo de 2 dias, com **492 fraudes**.

| Coluna | Descrição |
|---|---|
| `Time` | Segundos desde a primeira transação da base |
| `V1` a `V28` | Componentes principais (PCA) que anonimizam os dados sigilosos dos clientes |
| `Amount` | Valor da transação, em euros |
| `Class` | Variável-alvo: 0 = legítima, 1 = fraude |

> O CSV não está no repositório por passar de 100 MB. Veja como obtê-lo em [`data/README.md`](data/README.md).

## Etapas do projeto

**1. Entendimento e limpeza.** A base não tem valores nulos, mas tem 1.081 linhas duplicadas (19 delas fraudes). Elas foram removidas para que cópias idênticas não caíssem ao mesmo tempo no treino e no teste, o que inflaria as métricas. Com isso, as fraudes passaram de 492 para 473.

**2. Análise exploratória.**

- **Valor:** 36% das fraudes têm valor de até 1 €, contra 11% das legítimas. Isso é compatível com a prática de testar o cartão antes de compras maiores.
- **Horário:** a coluna `Time` foi convertida em hora do dia. As fraudes têm peso relativo maior na madrugada, com um pico na hora 2 (10,2% das fraudes contra 1,2% das legítimas).
- **Variáveis PCA:** V17, V14, V12 e V10 são as mais correlacionadas com a fraude.

<p align="center">
  <img src="imagens/boxplot_valor_por_classe.png" width="48%">
  <img src="imagens/transacoes_por_hora.png" width="48%">
</p>

**3. Preparação para modelagem.** Divisão estratificada em 80% treino e 20% teste. `Amount` e `Hora_dia` foram padronizados com `RobustScaler`, ajustado apenas no treino.

**4. Modelagem.** Foram comparadas três abordagens: Regressão Logística com SMOTE, XGBoost com SMOTE e XGBoost com peso de classe (`scale_pos_weight` ≈ 599). O SMOTE foi aplicado dentro de um pipeline do `imbalanced-learn`, para gerar dados sintéticos apenas no treino.

**5. Avaliação.** Como a acurácia engana em bases desbalanceadas (um modelo que nunca aponta fraude teria 99,8%), as métricas usadas foram precisão, recall, F1 e AUC-PR da classe fraude.

**6. Ajuste do ponto de corte.** Baixar o threshold de 0,50 para 0,10 recuperaria só 3 fraudes a mais, enquanto os bloqueios indevidos subiriam de 5 para 14. Por isso, o corte padrão de 0,50 foi mantido.

## Limitações

- A base cobre apenas 2 dias, o que impede captar sazonalidade ou mudanças no comportamento dos fraudadores ao longo do tempo.
- Com 95 fraudes no teste, cada caso classificado de forma diferente altera bastante as métricas.
- As variáveis anonimizadas impedem explicar ao cliente o motivo de um bloqueio.

## Próximos passos

- Validação cruzada estratificada, para resultados mais estáveis.
- Ajuste de hiperparâmetros do XGBoost.
- Definição do ponto de corte com base no custo real de uma fraude e de um bloqueio indevido.

## Como executar

```bash
git clone https://github.com/kessiagmacedo/Fraudes_Bancarias.git
cd Fraudes_Bancarias
pip install -r requirements.txt
```

Baixe a base (veja [`data/README.md`](data/README.md)), coloque o CSV na pasta `data/` e abra o `Fraude_Banco.ipynb` no Jupyter.

## Estrutura do repositório

```
Fraudes_Bancarias/
├── Fraude_Banco.ipynb        # notebook com todo o projeto
├── README.md
├── requirements.txt
├── apresentacao/             # slides em PDF e PowerPoint
├── imagens/                  # gráficos usados no README
└── data/                     # instruções para baixar a base
```

## Tecnologias

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · imbalanced-learn · XGBoost

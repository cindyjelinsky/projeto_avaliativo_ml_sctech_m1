# Análise Preditiva para Concessão de Crédito

## Sobre o projeto

Este projeto foi desenvolvido com o objetivo de analisar o perfil de clientes e construir um modelo de Machine Learning capaz de auxiliar na previsão de inadimplência em pedidos de crédito.

A ideia é utilizar informações como renda, tempo de trabalho, finalidade do empréstimo, histórico de crédito e outras características para identificar clientes com maior risco de não pagamento, apoiando a tomada de decisão na concessão de empréstimos.



## Problema de negócio

Instituições financeiras precisam equilibrar dois objetivos: conceder crédito para aumentar seus lucros e, ao mesmo tempo, reduzir o risco de inadimplência.

Uma decisão incorreta pode gerar impactos importantes. Aprovar crédito para um cliente que não conseguirá pagar pode causar prejuízo financeiro, enquanto negar crédito para um bom cliente representa perda de oportunidade de negócio.

Neste projeto foram aplicadas técnicas de análise de dados, preparação da base e Machine Learning para desenvolver um modelo capaz de auxiliar esse processo de decisão.



## Etapas desenvolvidas

- Análise Exploratória dos Dados (EDA)
- Tratamento e limpeza dos dados
- Engenharia de atributos (Feature Engineering)
- Codificação das variáveis categóricas
- Balanceamento das classes com SMOTE
- Escalonamento dos dados para o modelo KNN
- Treinamento e comparação dos modelos Árvore de Decisão e KNN
- Avaliação dos resultados e escolha do modelo final

---

## Resumo 

Durante a análise exploratória foi possível observar que a base apresentava dados duplicados, valores ausentes e alguns valores inconsistentes que precisaram ser tratados antes do treinamento dos modelos.

Também foi identificado um desbalanceamento entre clientes adimplentes e inadimplentes, tornando necessário o uso da técnica SMOTE para equilibrar as classes apenas no conjunto de treinamento e evitar vazamento de dados.

Foram avaliados dois algoritmos de classificação:

- Árvore de Decisão
- K-Nearest Neighbors (KNN)

Após testar diferentes configurações de hiperparâmetros, a Árvore de Decisão apresentou o melhor desempenho geral.

### Resultado final

 Árvore de Decisão - 91,49%
 KNN - 89,45% 

Além da maior acurácia, a Árvore de Decisão apresentou melhor capacidade de identificar clientes inadimplentes (maior Recall para a classe de risco), sendo considerada a alternativa mais adequada para apoiar decisões de concessão de crédito.



## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

---

## Cindy H. Jelinsky

Projeto desenvolvido como atividade prática do curso de Machine Learning e Visão Computacional - SCTECH

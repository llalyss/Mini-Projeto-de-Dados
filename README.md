# Mini-Projeto de Dados

# Prática de Machine Learning: Titanic

Projeto da Trilha UFPE (Introdução a Machine Learning).
Notebook que vai dos dados crus até uma previsão, usando scikit-learn
no dataset do Titanic (891 passageiros), prevendo quem sobreviveu.

## O que eu fiz
- Carreguei e explorei os dados (mulheres: 74% de sobrevivência; homens: 19%).
- Separei treino e teste (80% / 20%).
- Medi a régua com um DummyClassifier: 61,5% de acerto.
- Treinei uma árvore de decisão (max_depth=3): 79,3% de acerto no teste.
- Vi onde ela erra com a matriz de confusão (mais falsos negativos que falsos positivos).
- Observei o overfitting variando a profundidade: o treino chegou a 98%, mas o teste ficou perto de 80%.
- Previ a minha própria chance de sobreviver.
- Bônus: agrupei os passageiros com K-means (4 grupos).

## O que aprendi
- Avaliar no teste, não no treino.
- Mais complexidade nem sempre é melhor (overfitting).
- Desconfiar de acertos perfeitos.

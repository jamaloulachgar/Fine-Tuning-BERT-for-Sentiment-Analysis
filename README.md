# 🧠 Sentiment Analysis with BERT

Ce projet consiste en une analyse de sentiments (classification binaire positif/négatif) appliquée aux critiques de films IMDB, en utilisant plusieurs variantes du modèle **BERT** via **PyTorch** et la bibliothèque **Hugging Face Transformers**.

## 📌 Contexte

Réalisé dans le cadre de mon parcours en **Science et Ingénierie des Données**, ce projet illustre ma maîtrise des modèles de langue (LLMs) et des techniques de fine-tuning pour des tâches de NLP.

## 🧩 Données

Le jeu de données utilisé est le **IMDB Movie Reviews Dataset**, disponible sur [Kaggle](https://www.kaggle.com/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews).  
Il contient 50 000 critiques, équilibrées entre 25 000 positives et 25 000 négatives.

- **Format** : Une critique par ligne, les 12 500 premières lignes sont positives (label 0), suivies de 12 500 négatives (label 1).
- **Téléchargement** : Les données et les poids des modèles sont disponibles via [ce lien Google Drive](https://drive.google.com/drive/folders/1kgy7_0XwGGfbWsY6Y5PUpoCLwoSLt_Rc?usp=sharing).

## 🛠️ Modèles utilisés

Trois architectures BERT ont été testées :

1. **`BertForSequenceClassification`** (Hugging Face)
2. **`BertModel`** (Hugging Face) + couche de classification personnalisée
3. **BERT pré-entraîné PyTorch** (implémentation manuelle)

## 📈 Résultats

### BertForSequenceClassification

| Classe | Precision | Recall | F1-Score | Support |
|--------|-----------|--------|----------|---------|
| 0 (Positif) | 0.90 | 0.93 | 0.91 | 12 500 |
| 1 (Négatif) | 0.93 | 0.90 | 0.91 | 12 500 |
| **Accuracy** | | | **0.91** | 25 000 |
| **Macro Avg** | 0.91 | 0.91 | 0.91 | 25 000 |
| **Weighted Avg** | 0.91 | 0.91 | 0.91 | 25 000 |

### BertModel + Fine-Tuning

- **Accuracy finale après optimisation** : **93%**

## 🧪 Optimisation

Des expériences d'optimisation des hyperparamètres ont été menées pour améliorer les performances du modèle.  
Vous pouvez consulter le notebook d'optimisation ici :

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1DP9JHqsDPTweMtCpi-i1fnSYjR657PGQ?usp=sharing)

## 🚀 Compétences mobilisées

- **Fine-Tuning de modèles BERT** avec Hugging Face
- **Prétraitement de texte** : tokenization, padding dynamique
- **Évaluation de modèles** : accuracy, precision, recall, F1-score
- **Visualisation et analyse** des performances
- **Optimisation hyperparamétrique**

## 📁 Structure du projet
├── data/                   # Jeu de données IMDB
├── models/                 # Poids des modèles sauvegardés
├── notebooks/              # Notebooks d'entraînement et d'optimisation
├── src/
│   ├── train.py           # Script d'entraînement
│   ├── eval.py            # Script d'évaluation
│   └── utils.py           # Fonctions utilitaires
├── README.md
└── requirements.txt


## 📎 Auteur

**Jamal OULACHGAR**  
Étudiant en M2 Science et Ingénierie des Données  
- 📧 oulachgarjamal@gmail.com  
- 🔗 [LinkedIn](https://linkedin.com/in/jamal-oulachgar)  
- 🌐 [Portfolio](https://oulachgarjamal.netifr.app/)  
- 💻 [GitHub](https://github.com/jamaloulachgar)

---

N'hésitez pas à me contacter pour toute question ou collaboration !

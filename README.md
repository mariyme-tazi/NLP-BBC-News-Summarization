# 📝 Automatic Text Summarization (NLP)
This project implements an automatic text summarization system using Natural Language Processing techniques.
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

> Projet NLP - Résumé automatique utilisant BART et T5 sur le dataset BBC News

## 🎯 Description

Ce projet implémente un système complet de résumé automatique de texte en anglais.
Trois approches sont comparées:

- **TextRank** (Extractif)
- **BART** (Abstractif)  
- **T5** (Abstractif)

## 📊 Dataset

- **Source**: BBC News Summary
- **Taille**: 2,225 articles
- **Catégories**: Business, Entertainment, Politics, Sport, Tech

## 🚀 Résultats

| Modèle | ROUGE-1 | ROUGE-2 | ROUGE-L |
|--------|---------|---------|---------|
| TextRank | 0.412 | 0.168 | 0.298 |
| BART | 0.524 | 0.289 | 0.441 |
| T5 | 0.498 | 0.267 | 0.421 |

🏆 Meilleur modèle: **BART**
## 📓 Notebook
The main implementation is available in the Jupyter Notebook.

## 🛠 Technologies
- Python
- NLP
- Jupyter Notebook

## 👩‍💻 Author
Mariyme Tazi

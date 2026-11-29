
# RAG OpenAgenda — AI Event Recommendation Assistant

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Mistral AI](https://img.shields.io/badge/Mistral-AI-orange)
![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-009688?logo=fastapi)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?logo=docker)
![RAGAS](https://img.shields.io/badge/RAGAS-Evaluation-brightgreen)
![Pytest](https://img.shields.io/badge/Pytest-Testing-yellow)

## Présentation du projet

Développement d'un assistant intelligent de recommandation d'événements culturels à partir des données ouvertes OpenAgenda.

Le projet repose sur une architecture RAG (Retrieval-Augmented Generation), combinant recherche vectorielle, traitement du langage naturel et modèles de langage génératifs.

L'objectif est de fournir des réponses contextualisées en s'appuyant sur des données événementielles plutôt que sur les seules connaissances du LLM.

## Objectifs

- Collecter et préparer des données issues d'OpenAgenda.
- Construire une base de connaissances vectorielle.
- Développer un pipeline RAG avec LangChain.
- Générer des recommandations contextualisées avec Mistral AI.
- Exposer les fonctionnalités via une API REST.
- Évaluer la qualité des réponses générées.
- Conteneuriser l'application avec Docker.

## Architecture du système

```mermaid
flowchart TD
    A[OpenAgenda Data] --> B[Data Cleaning]
    B --> C[Hugging Face Embeddings]
    C --> D[FAISS Vector Index]
    E[User Question] --> F[Semantic Retrieval]
    D --> F
    F --> G[LangChain RAG Pipeline]
    E --> G
    G --> H[Mistral AI]
    H --> I[Contextualized Response]
    J[FastAPI] --> E
    I --> J
```

## Fonctionnalités principales

### Data Engineering

- Collecte des données événementielles.
- Nettoyage et transformation des données.
- Préparation des documents pour l'indexation.
- Génération des représentations vectorielles.

### Retrieval-Augmented Generation

- Recherche sémantique avec FAISS.
- Récupération des documents pertinents.
- Orchestration du pipeline avec LangChain.
- Génération de réponses avec Mistral AI.

### API REST

- Exposition du système RAG avec FastAPI.
- Interrogation de la base de connaissances.
- Reconstruction de l'index vectoriel.
- Documentation interactive Swagger.

### Évaluation et tests

- Jeu de données d'évaluation annoté.
- Évaluation des réponses avec RAGAS.
- Tests automatisés avec Pytest.
- Analyse de la qualité des réponses générées.

## Stack technique

| Domaine | Technologies |
|---|---|
| Programmation | Python 3.11 |
| Intelligence artificielle | Mistral AI |
| Architecture RAG | LangChain |
| Embeddings | Hugging Face |
| Recherche vectorielle | FAISS |
| API REST | FastAPI, Uvicorn |
| Évaluation | RAGAS |
| Tests | Pytest |
| Conteneurisation | Docker |
| Versionnement | Git, GitHub |
| Source de données | OpenAgenda |

## Structure du projet

```text
rag-openagenda/
├── data/
├── evaluation/
├── faiss_index/
├── src/
├── tests/
├── ragas_results.csv
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/userANNA123/rag-openagenda.git
cd rag-openagenda
```

### 2. Créer un environnement virtuel

```bash
python -m venv env
```

Windows :

```bash
env\Scripts\activate
```

Linux / macOS :

```bash
source env/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer les variables d'environnement

Créer un fichier `.env` à la racine du projet :

```env
MISTRAL_API_KEY=your_api_key
```

Ne jamais publier la clé API sur GitHub.

## Construction de l'index vectoriel

```bash
python src/data_loader.py
python src/clean_data.py
python src/build_faiss_index.py
```

## Lancement du chatbot

```bash
python src/chatbot.py
```

## Lancement de l'API FastAPI

```bash
uvicorn src.api:app --reload
```

Documentation Swagger :

http://127.0.0.1:8000/docs

## Endpoints API

| Méthode | Endpoint | Description |
|---|---|---|
| POST | `/ask` | Interroger le système RAG |
| POST | `/rebuild` | Reconstruire l'index vectoriel |

### Exemple de requête

```json
{
  "question": "Quels événements culturels sont disponibles à Paris ?"
}
```


## Évaluation et performances

Le système RAG a été évalué à l'aide du framework
RAGAS sur un jeu de 5 questions portant sur les
événements culturels issus d'OpenAgenda.

### Résultats

| Métrique | Score moyen |
|---|---:|
| Faithfulness | 67,47 % |
| Context Precision | 57,41 % |
| Context Recall | 20,00 % |
| Answer Relevancy | Non disponible |

### Analyse des résultats

- Le système présente une fidélité moyenne de
  67,47 % aux informations récupérées.
- La précision du contexte atteint 57,41 %.
- Le Context Recall de 20 % indique une couverture
  insuffisante des informations de référence.
- La métrique Answer Relevancy n'a pas fourni
  de résultats exploitables.

### Axes d'amélioration

- Optimiser la taille et le découpage des chunks.
- Ajuster le nombre de documents récupérés (Top-K).
- Tester différentes méthodes d'embeddings.
- Intégrer une étape de reranking.
- Améliorer les prompts de génération.
- Élargir le jeu de questions d'évaluation.
- Investiguer les valeurs manquantes d'Answer Relevancy.

### Reproductibilité

Les résultats détaillés de l'évaluation sont
disponibles dans le fichier
[ragas_results.csv](ragas_results.csv).

Ces résultats constituent une évaluation initiale
sur un échantillon limité et ne permettent pas
de généraliser les performances du système.


### Fichiers d'évaluation

- [Dataset d'évaluation](evaluation/evaluation_dataset.json)
- [Résultats RAGAS](ragas_results.csv)

## Tests automatisés

```bash
python -m pytest
```

## Déploiement avec Docker

Construire l'image Docker :

```bash
docker build -t rag-openagenda .
```

Lancer le conteneur :

```bash
docker run --env-file .env -p 8000:8000 rag-openagenda
```

## Compétences mobilisées

- Data Cleaning & Data Preparation
- Natural Language Processing (NLP)
- Generative AI & Large Language Models
- Retrieval-Augmented Generation (RAG)
- Vector Search & Embeddings
- REST API Development
- LLM Evaluation
- Software Testing
- Docker & Containerization
- Git & Version Control

## Perspectives d'amélioration

- Mémoire conversationnelle.
- Filtrage avancé des événements.
- Optimisation de la recherche vectorielle.
- Enrichissement de l'interface utilisateur.
- Authentification et sécurisation de l'API.
- Déploiement cloud.
- Extension du jeu de données d'évaluation.

## Auteur

**Anna Harba**

Data Analyst | Data Science & MLOps

Paris, France

[GitHub Profile](https://github.com/userANNA123)

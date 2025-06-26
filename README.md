# FashionTrend Intel : Analyse de Tendances Mode par IA

![Python Version](https://img.shields.io/badge/Python-3.12%2B-blue)
![Framework](https://img.shields.io/badge/Hugging_Face-API-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

Ce projet est un Proof of Concept (PoC) qui évalue la performance d'un modèle d'intelligence artificielle pour la segmentation sémantique d'images de mode. L'objectif est de déterminer si une technologie d'IA peut identifier de manière fiable les différents vêtements et accessoires sur des photos, en vue d'automatiser l'analyse des tendances.

## 🎯 Objectifs du Projet

* **Automatiser l'identification** : Envoyer des images à un modèle d'IA via une API pour détecter automatiquement les pièces vestimentaires (pantalons, robes, sacs, etc.).
* **Évaluer la performance** : Comparer les masques de segmentation générés par l'IA avec des masques de "vérité terrain" pour mesurer la précision.
* **Quantifier avec une métrique standard** : Utiliser le **Dice Score** comme indicateur de performance principal.
* **Analyser en profondeur** : Analyser les performances non seulement de manière globale, mais aussi spécifiquement pour chaque catégorie de vêtement.
* **Visualiser les résultats** : Générer des images et des graphiques clairs pour interpréter facilement les forces et les faiblesses du modèle.

## 🧰 Stack Technique

L'ensemble du code est structuré et exécuté au sein d'un **Jupyter Notebook**, s'appuyant sur la stack technique suivante :

* **Langage** : Python (>=3.12)
* **Analyse de données** : Pandas, NumPy
* **Traitement d'image** : Pillow (PIL)
* **Interaction API** : Requests
* **Visualisation** : Matplotlib, Seaborn
* **Modèle d'IA** : Inférence via l'API Hugging Face pour le modèle `mattmdjaga/segformer_b2_clothes`.
* **Environnement** : JupyterLab

## 🚀 Installation et Lancement

1.  **Cloner le dépôt**
    ```bash
    git clone [https://github.com/VOTRE_NOM/fashiontrendintel.git](https://github.com/VOTRE_NOM/fashiontrendintel.git)
    cd fashiontrendintel
    ```

2.  **Gérer les dépendances**
    Ce projet utilise [Poetry](https://python-poetry.org/) pour la gestion des dépendances.
    ```bash
    poetry install
    ```

3.  **Configurer les variables d'environnement**
    Le script nécessite un token d'API Hugging Face pour fonctionner. Créez un fichier `.env` à la racine du projet et ajoutez votre token :
    ```
    HF_API_TOKEN="hf_xxxxxxxxxxxxxxxxxxxxxxxxxxx"
    ```

4.  **Lancer le notebook**
    Démarrez JupyterLab pour ouvrir et exécuter le notebook `old_fashiontrendintel.ipynb`.
    ```bash
    poetry run jupyter-lab
    ```

## ⚙️ Utilisation

Le notebook `old_fashiontrendintel.ipynb` contient l'ensemble de la logique du projet.

1.  **Préparer les données** : Assurez-vous que vos images se trouvent dans le dossier `asset/top_influenceurs_2024/IMG/` et les masques de vérité terrain correspondants dans `asset/top_influenceurs_2024/Mask/`.
2.  **Exécuter les cellules** : Lancez les cellules du notebook de manière séquentielle. Le script va appeler l'API, calculer les scores, et générer les analyses.
3.  **Consulter les résultats** : Les images segmentées, les graphiques d'analyse et les fichiers CSV contenant les scores détaillés seront sauvegardés dans le dossier `asset/output/`.

## 🧠 Démarche Technique

Le processus d'analyse pour chaque image est le suivant :

1.  L'image est chargée et envoyée via une requête POST à l'API du modèle `segformer_b2_clothes` sur Hugging Face.
2.  L'API retourne une liste de segments détectés, chacun avec un `label` (ex: 'Pants') et un `mask` (masque binaire).
3.  Un masque de prédiction global en niveaux de gris est reconstruit en fusionnant tous les masques retournés, où chaque niveau de gris correspond à une classe de vêtement.
4.  Ce masque prédit est comparé au masque de vérité terrain à l'aide de la fonction `dice_score`.
5.  Les résultats (ID de l'image, scores, etc.) sont agrégés dans des DataFrames Pandas pour l'analyse finale.

## 📈 Pistes d'Amélioration

* **Passage à l'échelle** : Adapter le script pour traiter l'intégralité du jeu de données, et non seulement un échantillon (`range(5)`).
* **Benchmark de modèles** : Intégrer et évaluer d'autres modèles de segmentation pour comparer leurs performances sur ce cas d'usage.
* **Analyse d'erreurs approfondie** : Analyser plus en détail les images où le score est faible pour comprendre les cas d'échec récurrents du modèle.
* **Interface utilisateur** : Développer une application simple (avec Gradio ou Streamlit) pour permettre de téléverser une image et de visualiser la segmentation en direct.
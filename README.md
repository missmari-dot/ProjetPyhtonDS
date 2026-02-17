# 🔬 API de Traitement Automatique de Données

**Projet Python - M1 Data Science et Intelligence Artificielle (DSIA)**  
**Institut Supérieur d'Informatique (ISI)**  
**Professeur: Monsieur BARRO**

---

## 📋 Table des Matières

- [Description](#description)
- [Fonctionnalités](#fonctionnalités)
- [Technologies Utilisées](#technologies-utilisées)
- [Architecture du Projet](#architecture-du-projet)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Documentation API](#documentation-api)
- [Captures d'écran](#captures-décran)
- [Auteurs](#auteurs)

---

## 📝 Description

Cette application automatise le processus de traitement et de nettoyage des données. Elle offre une interface web intuitive permettant aux utilisateurs de télécharger des fichiers de données (CSV, Excel, JSON, XML), d'analyser leur qualité, et de les nettoyer automatiquement en appliquant diverses techniques de Data Processing.

### Problématiques résolues:
- ✅ Détection et traitement des valeurs manquantes
- ✅ Détection et traitement des valeurs aberrantes (outliers)
- ✅ Suppression des doublons
- ✅ Normalisation des données numériques

---

## 🎯 Fonctionnalités

### 1. Analyse de Données
- Upload de fichiers multiples formats (CSV, Excel, JSON, XML)
- Analyse automatique de la structure des données
- Détection des problèmes de qualité:
  - Valeurs manquantes par colonne
  - Doublons
  - Valeurs aberrantes
  - Types de données

### 2. Traitement des Valeurs Manquantes
Stratégies disponibles:
- **Moyenne (Mean)**: Remplace par la moyenne (colonnes numériques)
- **Médiane (Median)**: Remplace par la médiane (colonnes numériques)
- **Mode**: Remplace par la valeur la plus fréquente
- **Suppression**: Supprime les lignes contenant des valeurs manquantes

### 3. Traitement des Valeurs Aberrantes
Méthodes de détection:
- **IQR (Interquartile Range)**: Détecte les valeurs en dehors de [Q1-1.5×IQR, Q3+1.5×IQR]
- **Z-Score**: Détecte les valeurs avec |z| > 3

Actions possibles:
- **Cap (Limiter)**: Remplace les outliers par les bornes acceptables
- **Remove (Supprimer)**: Supprime les lignes contenant des outliers

### 4. Normalisation
Méthodes disponibles:
- **Standardisation (Z-score)**: Transforme avec moyenne=0 et écart-type=1
- **Min-Max Scaling**: Transforme dans l'intervalle [0, 1]

### 5. Export
Formats de sortie:
- CSV
- Excel (.xlsx)
- JSON

---

## 🛠️ Technologies Utilisées

### Backend
- **Flask 3.0.0**: Framework web Python
- **Flask-CORS 4.0.0**: Gestion CORS
- **Pandas 2.1.4**: Manipulation de données
- **NumPy 1.26.2**: Calculs numériques
- **Scikit-learn 1.3.2**: Normalisation et preprocessing
- **OpenPyXL 3.1.2**: Lecture/écriture Excel

### Frontend
- **React 18.2.0**: Framework JavaScript
- **Axios 1.6.2**: Requêtes HTTP
- **React Dropzone 14.2.3**: Upload de fichiers par glisser-déposer
- **CSS3**: Styling moderne avec gradients et animations

---

## 📁 Architecture du Projet

```
data-processing-api/
├── backend/
│   ├── app.py                 # Application Flask principale
│   ├── requirements.txt       # Dépendances Python
│   ├── uploads/              # Fichiers temporaires uploadés
│   └── processed/            # Fichiers traités
│
├── frontend/
│   ├── public/
│   │   └── index.html        # Page HTML principale
│   ├── src/
│   │   ├── components/
│   │   │   ├── FileUpload.js          # Composant upload
│   │   │   ├── AnalysisResults.js     # Résultats d'analyse
│   │   │   ├── ProcessingOptions.js   # Options de traitement
│   │   │   └── ProcessingReport.js    # Rapport final
│   │   ├── App.js            # Composant principal
│   │   ├── App.css           # Styles CSS
│   │   └── index.js          # Point d'entrée React
│   └── package.json          # Dépendances Node.js
│
├── README.md                 # Documentation (ce fichier)
├── INSTALL.md                # Guide d'installation
└── USER_GUIDE.md             # Guide utilisateur
```

---

## 🚀 Installation

### Prérequis
- Python 3.8 ou supérieur
- Node.js 14 ou supérieur
- npm ou yarn

### Installation Backend

```bash
# 1. Naviguer vers le dossier backend
cd backend

# 2. Créer un environnement virtuel
python -m venv venv

# 3. Activer l'environnement virtuel
# Sur Windows:
venv\Scripts\activate
# Sur macOS/Linux:
source venv/bin/activate

# 4. Installer les dépendances
pip install -r requirements.txt

# 5. Lancer le serveur Flask
python app.py
```

Le serveur sera accessible sur `http://localhost:5000`

### Installation Frontend

```bash
# 1. Naviguer vers le dossier frontend
cd frontend

# 2. Installer les dépendances
npm install

# 3. Lancer l'application React
npm start
```

L'application sera accessible sur `http://localhost:3000`

---

## 💻 Utilisation

### Workflow complet:

1. **Upload du fichier**
   - Glissez-déposez votre fichier ou cliquez pour sélectionner
   - Formats acceptés: CSV, Excel, JSON, XML

2. **Analyse**
   - Cliquez sur "Analyser le fichier"
   - Consultez les statistiques et problèmes détectés

3. **Configuration du traitement**
   - Choisissez les stratégies de traitement:
     - Valeurs manquantes
     - Valeurs aberrantes
     - Méthode de normalisation
   - Sélectionnez le format de sortie

4. **Traitement**
   - Cliquez sur "Lancer le traitement"
   - Attendez la fin du processus

5. **Téléchargement**
   - Consultez le rapport détaillé
   - Téléchargez le fichier nettoyé

---

## 📡 Documentation API

### Endpoints disponibles:

#### 1. Health Check
```http
GET /api/health
```
Vérifie l'état de l'API.

**Réponse:**
```json
{
  "status": "ok",
  "message": "API is running"
}
```

#### 2. Analyser un fichier
```http
POST /api/analyze
```

**Paramètres:**
- `file`: Fichier à analyser (CSV, Excel, JSON, XML)

**Réponse:**
```json
{
  "filename": "data.csv",
  "rows": 1000,
  "columns": 10,
  "column_names": ["col1", "col2", ...],
  "missing_values": {"col1": 5, "col2": 0},
  "duplicates": 10,
  "outliers": {"col1": 15},
  "preview": [...]
}
```

#### 3. Traiter un fichier
```http
POST /api/process
```

**Paramètres:**
- `file`: Fichier à traiter
- `missing_strategy`: 'mean', 'median', 'mode', ou 'drop'
- `outlier_method`: 'iqr' ou 'zscore'
- `outlier_action`: 'cap' ou 'remove'
- `normalization_method`: 'standard' ou 'minmax'
- `output_format`: 'csv', 'excel', ou 'json'

**Réponse:**
```json
{
  "success": true,
  "report": {
    "original_rows": 1000,
    "final_rows": 985,
    "rows_removed": 15,
    "steps": [...]
  },
  "download_url": "/api/download/filename.csv"
}
```

#### 4. Télécharger un fichier traité
```http
GET /api/download/<filename>
```

Télécharge le fichier traité.

---

## 📊 Exemple de Traitement

### Avant le traitement:
```
| ID | Age | Salary | City      |
|----|-----|--------|-----------|
| 1  | 25  | 50000  | Paris     |
| 2  | NaN | 60000  | Lyon      |
| 3  | 30  | 999999 | Marseille |
| 1  | 25  | 50000  | Paris     | (doublon)
```

### Après le traitement:
```
| ID | Age  | Salary   | City      |
|----|------|----------|-----------|
| 1  | 0.25 | -0.5     | Paris     |
| 2  | 0.50 | 0.0      | Lyon      |
| 3  | 0.75 | 0.5      | Marseille |
```

Modifications appliquées:
- ✅ Valeur manquante (Age) remplacée par la moyenne
- ✅ Valeur aberrante (Salary=999999) limitée
- ✅ Doublon supprimé
- ✅ Données normalisées (Standardisation)

---

## 🎨 Captures d'écran

### 1. Page d'accueil - Upload
Interface de glisser-déposer intuitive pour uploader les fichiers.

### 2. Résultats d'analyse
Affichage détaillé des statistiques et problèmes détectés.

### 3. Configuration du traitement
Sélection des options de nettoyage et normalisation.

### 4. Rapport final
Résumé complet du traitement avec possibilité de téléchargement.

---

## 🧪 Tests

### Tester l'API avec curl:

```bash
# Health check
curl http://localhost:5000/api/health

# Analyser un fichier
curl -X POST -F "file=@data.csv" http://localhost:5000/api/analyze

# Traiter un fichier
curl -X POST \
  -F "file=@data.csv" \
  -F "missing_strategy=mean" \
  -F "outlier_method=iqr" \
  -F "outlier_action=cap" \
  -F "normalization_method=standard" \
  -F "output_format=csv" \
  http://localhost:5000/api/process
```

---

## 🔒 Sécurité

- Limitation de la taille des fichiers (16 MB max)
- Validation des extensions de fichiers
- Noms de fichiers sécurisés (secure_filename)
- CORS configuré pour l'environnement de développement

---

## 🚧 Améliorations futures

- [ ] Authentification des utilisateurs
- [ ] Historique des traitements
- [ ] Support de plus de formats (Parquet, HDF5)
- [ ] Visualisations interactives des données
- [ ] API REST complète avec documentation Swagger
- [ ] Déploiement sur cloud (Heroku, AWS, Azure)
- [ ] Batch processing pour fichiers volumineux
- [ ] Export des rapports en PDF

---

## 👥 Auteurs

**Binôme:**
- Étudiant 1: [Nom Prénom]
- Étudiant 2: [Nom Prénom]

**Classe:** M1 Data Science et Intelligence Artificielle (DSIA)  
**Institution:** Institut Supérieur d'Informatique (ISI)  
**Professeur:** Monsieur BARRO

---

## 📄 Licence

Ce projet est réalisé dans le cadre académique et est destiné à des fins éducatives.

---

## 🙏 Remerciements

- Merci au Professeur BARRO pour l'encadrement du projet
- Merci à l'équipe pédagogique de l'ISI
- Documentation Flask: https://flask.palletsprojects.com/
- Documentation React: https://react.dev/
- Documentation Pandas: https://pandas.pydata.org/

---

**Date de rendu:** 14 jours après réception de l'épreuve  
**Dernière mise à jour:** Janvier 2026

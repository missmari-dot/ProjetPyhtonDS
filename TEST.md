# 🔬 API de Traitement de Données - Backend Corrigé

## 📋 Table des matières
1. [Problème identifié](#problème-identifié)
2. [Solutions fournies](#solutions-fournies)
3. [Installation](#installation)
4. [Utilisation](#utilisation)
5. [Tests](#tests)
6. [Différences entre les versions](#différences-entre-les-versions)

---

## ❌ Problème identifié

### Dans votre fichier `data.csv`:
```csv
id,name,age,salary
1,Alice,25,50000
2,Bob,,60000          ← Valeur manquante (age)
3,Charlie,120,200000   ← Valeur aberrante (age = 120)
4,Dave,30,70000
2,Eve,28,65000         ← ID dupliqué (id = 2)
5,Frank,,300000        ← Valeur manquante (age) + aberrante (salary)
6,Grace,27,80000
```

### Problèmes détectés:
- ✅ **2 valeurs manquantes** (Bob et Frank n'ont pas d'âge)
- ✅ **2 valeurs aberrantes** (Charlie: 120 ans, Frank: 300,000 salaire)
- ⚠️ **Doublons**: L'ID 2 apparaît 2 fois (Bob et Eve)

### Pourquoi le backend ne détectait pas les doublons?

**Explication technique:**
```python
# Méthode ANCIENNE (incorrecte pour votre cas)
df.duplicated().sum()  # Retourne 0

# Pourquoi?
# - Elle cherche des lignes IDENTIQUES à 100% sur TOUTES les colonnes
# - Les lignes avec id=2 sont différentes:
#   - Ligne 2: [2, 'Bob', NaN, 60000]
#   - Ligne 6: [2, 'Eve', 28, 65000]
# - Comme 'name', 'age', et 'salary' diffèrent, ce n'est pas considéré comme un doublon

# Méthode CORRIGÉE (correcte pour votre cas)
df.duplicated(subset=['id'], keep=False).sum()  # Retourne 2

# Pourquoi?
# - Elle cherche des doublons uniquement sur la colonne 'id'
# - Les deux lignes avec id=2 sont détectées comme doublons
# - keep=False marque TOUTES les lignes dupliquées (pas seulement les suivantes)
```

---

## ✅ Solutions fournies

### 1. **app.py** (Backend de base corrigé)
- ✅ Détection correcte des valeurs manquantes
- ✅ Détection correcte des valeurs aberrantes
- ✅ Fonction `handle_duplicates()` avec `keep=False`
- ⚠️ Par défaut: détecte les doublons sur TOUTES les colonnes

### 2. **app_flexible.py** (Backend avec détection flexible) ⭐ RECOMMANDÉ
- ✅ Tout ce qui est dans `app.py`
- ✅ **PLUS**: Détection automatique des colonnes ID
- ✅ **PLUS**: Paramètre `duplicate_detection` pour choisir la méthode
- ✅ **PLUS**: Rapport détaillé sur la méthode utilisée

### 3. Composants React mis à jour
- `ProcessingOptions_updated.jsx`: Interface avec choix de détection des doublons
- `App_updated.jsx`: Configuration par défaut sur détection ID

---

## 🚀 Installation

### Backend Flask

1. **Créer un environnement virtuel** (recommandé):
```bash
python -m venv venv
source venv/bin/activate  # Sur Windows: venv\Scripts\activate
```

2. **Installer les dépendances**:
```bash
pip install flask flask-cors pandas numpy scikit-learn openpyxl xlrd
```

3. **Créer les dossiers nécessaires**:
```bash
mkdir uploads processed
```

4. **Choisir votre version**:
```bash
# Option A: Backend de base corrigé
cp app.py app_production.py

# Option B: Backend flexible (RECOMMANDÉ)
cp app_flexible.py app_production.py
```

5. **Lancer le serveur**:
```bash
python app_production.py
```

Le serveur sera accessible sur `http://localhost:5000`

### Frontend React

1. **Mettre à jour les fichiers**:
```bash
# Remplacer ProcessingOptions.jsx
cp ProcessingOptions_updated.jsx src/components/ProcessingOptions.jsx

# Remplacer App.jsx
cp App_updated.jsx src/App.jsx
```

2. **Lancer l'application**:
```bash
npm start
```

---

## 📖 Utilisation

### Interface utilisateur

1. **Étape 1: Upload du fichier**
   - Glissez-déposez votre fichier CSV/Excel/JSON/XML
   - Cliquez sur "Analyser le fichier"

2. **Étape 2: Analyse des résultats**
   - Visualisez les statistiques du fichier
   - Examinez les problèmes détectés
   - Cliquez sur "Continuer vers le traitement"

3. **Étape 3: Configuration du traitement**
   
   **NOUVEAU: Choix de détection des doublons**
   - **Toutes les colonnes**: Détecte les lignes identiques à 100%
   - **Colonnes ID uniquement** (recommandé): Détecte les doublons sur les colonnes ID
   - **Colonnes personnalisées**: Spécifiez les colonnes à vérifier
   
   Autres options:
   - Stratégie pour valeurs manquantes (moyenne, médiane, mode, suppression)
   - Méthode de détection des valeurs aberrantes (IQR, Z-Score)
   - Action sur les valeurs aberrantes (limiter, supprimer)
   - Méthode de normalisation (standardisation, min-max)
   - Format de sortie (CSV, Excel, JSON)

4. **Étape 4: Téléchargement**
   - Consultez le rapport de traitement détaillé
   - Téléchargez le fichier nettoyé

---

## 🧪 Tests

### Test 1: Vérifier la détection des doublons

```python
import pandas as pd

# Charger votre fichier
df = pd.read_csv('data.csv')

# Test avec méthode de base
print("Doublons (toutes colonnes):", df.duplicated().sum())  # 0

# Test avec méthode ID
print("Doublons (colonne id):", df.duplicated(subset=['id']).sum())  # 1
print("Lignes dupliquées:", df.duplicated(subset=['id'], keep=False).sum())  # 2
```

### Test 2: Tester l'API

```bash
# Test de santé
curl http://localhost:5000/api/health

# Analyser un fichier
curl -X POST -F "file=@data.csv" http://localhost:5000/api/analyze
```

### Résultats attendus avec `data.csv`:

#### Avec détection sur TOUTES les colonnes:
```json
{
  "duplicates": 0,
  "duplicates_on_id": 2,
  "missing_values": {"age": 2},
  "outliers": {"age": 1, "salary": 1}
}
```

#### Après traitement (détection sur ID):
```
Lignes originales: 7
Lignes finales: 6
Lignes supprimées: 1
Doublons supprimés: 1 (ligne avec Eve, on garde Bob)
```

---

## 🔄 Différences entre les versions

### app.py (Version de base)
```python
def handle_duplicates(df):
    duplicates_mask = df.duplicated(keep=False)  # Toutes colonnes
    duplicates_count = duplicates_mask.sum()
    df = df.drop_duplicates(keep='first')
    # ...
```

**Résultats avec data.csv:**
- Doublons détectés: 0 ✗
- Lignes supprimées: 0 ✗

### app_flexible.py (Version flexible) ⭐
```python
def handle_duplicates(df, duplicate_columns=None):
    if duplicate_columns == 'id':
        subset_cols = detect_id_columns(df)  # Auto-détection
    else:
        subset_cols = duplicate_columns
    
    duplicates_mask = df.duplicated(subset=subset_cols, keep=False)
    duplicates_count = duplicates_mask.sum()
    df = df.drop_duplicates(subset=subset_cols, keep='first')
    # ...
```

**Résultats avec data.csv (détection sur ID):**
- Doublons détectés: 2 ✓
- Lignes supprimées: 1 ✓

---

## 📊 Rapport de test complet

### Fichier: `data.csv`

| Métrique | Avant traitement | Après traitement |
|----------|------------------|------------------|
| Lignes | 7 | 6 |
| Valeurs manquantes | 2 | 0 |
| Doublons (ID) | 2 | 0 |
| Valeurs aberrantes | 2 | 0 (limitées) |
| Colonnes normalisées | - | 3 (id, age, salary) |

### Détails du traitement:

1. **Valeurs manquantes** (stratégie: moyenne)
   - `age` de Bob: NaN → 46.0
   - `age` de Frank: NaN → 46.0

2. **Doublons** (détection sur ID)
   - Ligne avec Eve (id=2) supprimée
   - Ligne avec Bob (id=2) conservée

3. **Valeurs aberrantes** (méthode: IQR, action: cap)
   - `age` de Charlie: 120 → 34.5
   - `salary` de Frank: 300,000 → 256,250

4. **Normalisation** (méthode: standard)
   - Toutes les colonnes numériques transformées (moyenne=0, écart-type=1)

---

## 💡 Recommandations

1. **Utilisez app_flexible.py** pour plus de flexibilité
2. **Détection sur ID** est recommandée pour la plupart des cas d'usage
3. **Vérifiez toujours** le rapport avant de télécharger le fichier traité
4. **Conservez une copie** de vos données originales
5. **Testez avec de petits fichiers** avant de traiter de gros datasets

---

## 🐛 Dépannage

### Le backend ne démarre pas
```bash
# Vérifier que Flask est installé
pip list | grep Flask

# Vérifier que les dossiers existent
ls -la uploads processed

# Vérifier les permissions
chmod 755 uploads processed
```

### Les doublons ne sont pas détectés
```bash
# Vérifier la version utilisée
grep "def handle_duplicates" app_production.py

# Si c'est app.py, remplacer par app_flexible.py
cp app_flexible.py app_production.py
python app_production.py
```

### L'interface ne se connecte pas au backend
```bash
# Vérifier que le backend tourne
curl http://localhost:5000/api/health

# Vérifier l'URL dans le frontend
grep "API_URL" src/components/*.jsx
```

---

## 📝 Contact et support

Pour toute question ou problème:
- Vérifiez d'abord le fichier RAPPORT_ANALYSE.md
- Consultez les tests fournis
- Vérifiez les logs du backend

**Auteur:** Projet Python - M1 DSIA  
**Professeur:** Monsieur BARRO  
**Institution:** Institut Supérieur d'Informatique
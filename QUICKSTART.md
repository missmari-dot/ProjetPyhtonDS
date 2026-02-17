# 🚀 DÉMARRAGE RAPIDE - API de Traitement de Données

## ⚡ Installation en 5 minutes

### Étape 1: Backend (Terminal 1)
```bash
cd data-processing-api/backend
python -m venv venv

# Windows:
venv\Scripts\activate

# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
python app.py
```

✅ Backend lancé sur: http://localhost:5000

---

### Étape 2: Frontend (Terminal 2)
```bash
cd data-processing-api/frontend
npm install
npm start
```

✅ Frontend lancé sur: http://localhost:3000

---

## 📁 Structure du Projet

```
data-processing-api/
├── backend/
│   ├── app.py                    # API Flask principale
│   ├── requirements.txt          # Dépendances Python
│   ├── test_app.py              # Tests unitaires
│   └── Dockerfile               # Configuration Docker
│
├── frontend/
│   ├── src/
│   │   ├── App.js               # Application principale
│   │   ├── App.css              # Styles
│   │   └── components/          # Composants React
│   │       ├── FileUpload.js
│   │       ├── AnalysisResults.js
│   │       ├── ProcessingOptions.js
│   │       └── ProcessingReport.js
│   ├── package.json
│   └── Dockerfile
│
├── README.md                     # Documentation principale
├── INSTALL.md                    # Guide d'installation détaillé
├── USER_GUIDE.md                 # Guide utilisateur
├── PRESENTATION.md               # Présentation du projet
├── CHECKLIST.md                  # Validation du projet
├── test_data.csv                 # Données de test
└── docker-compose.yml            # Configuration Docker Compose
```

---

## 🎯 Fonctionnalités Principales

### 1. Traitement des Valeurs Manquantes
- ✅ Moyenne (Mean)
- ✅ Médiane (Median)
- ✅ Mode
- ✅ Suppression (Drop)

### 2. Traitement des Valeurs Aberrantes
- ✅ IQR (Interquartile Range)
- ✅ Z-Score
- ✅ Cap (Limitation)
- ✅ Remove (Suppression)

### 3. Traitement des Doublons
- ✅ Détection automatique
- ✅ Suppression automatique

### 4. Normalisation
- ✅ Standardisation (Z-score)
- ✅ Min-Max Scaling

### 5. Formats Supportés
- ✅ CSV
- ✅ Excel (.xlsx, .xls)
- ✅ JSON
- ✅ XML

---

## 🧪 Tester avec les Données de Test

```bash
# Le fichier test_data.csv est fourni
# Il contient:
# - Valeurs manquantes
# - Valeurs aberrantes
# - Doublons
# - Colonnes numériques et catégoriques
```

---

## 📚 Documentation Disponible

1. **README.md** - Vue d'ensemble du projet
2. **INSTALL.md** - Installation détaillée + dépannage
3. **USER_GUIDE.md** - Guide complet pour les utilisateurs
4. **PRESENTATION.md** - Présentation académique du projet
5. **CHECKLIST.md** - Validation de conformité

---

## 🐳 Lancement avec Docker (Optionnel)

```bash
# Lancer tout le projet avec Docker
docker-compose up

# Accéder à:
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
```

---

## 🧪 Lancer les Tests

```bash
cd backend
python test_app.py
```

---

## 📊 Endpoints API

### 1. Health Check
```
GET /api/health
```

### 2. Analyser un fichier
```
POST /api/analyze
Body: file (multipart/form-data)
```

### 3. Traiter un fichier
```
POST /api/process
Body: 
  - file
  - missing_strategy (mean|median|mode|drop)
  - outlier_method (iqr|zscore)
  - outlier_action (cap|remove)
  - normalization_method (standard|minmax)
  - output_format (csv|excel|json)
```

### 4. Télécharger un fichier
```
GET /api/download/<filename>
```

---

## ❓ Problèmes Courants

### Backend ne démarre pas
```bash
# Vérifier Python
python --version

# Réinstaller les dépendances
pip install -r requirements.txt
```

### Frontend ne démarre pas
```bash
# Nettoyer et réinstaller
rm -rf node_modules package-lock.json
npm install
npm start
```

### Port déjà utilisé
```bash
# Backend: changer le port dans app.py (ligne finale)
app.run(debug=True, host='0.0.0.0', port=5001)

# Frontend: créer .env avec
PORT=3001
```

---

## 👥 Équipe

**Binôme:**
- Étudiant 1: [Nom]
- Étudiant 2: [Nom]

**Classe:** M1 DSIA  
**Institution:** ISI  
**Professeur:** M. BARRO

---

## 📞 Support

Consultez la documentation complète dans:
- README.md
- INSTALL.md
- USER_GUIDE.md

---

## ✅ Checklist Rapide

Avant de rendre le projet:

- [ ] Backend démarre sans erreur
- [ ] Frontend démarre sans erreur
- [ ] Test avec un fichier CSV fonctionne
- [ ] Tous les formats sont supportés
- [ ] Documentation complète
- [ ] Tests unitaires passent
- [ ] Code commenté
- [ ] Noms des étudiants ajoutés

---

**🎉 Bonne chance avec votre projet! 🎉**

**Date limite:** 14 jours après réception  
**Version:** 1.0.0  
**Dernière mise à jour:** Janvier 2026

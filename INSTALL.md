# 📦 Guide d'Installation Détaillé

## Table des matières
1. [Prérequis](#prérequis)
2. [Installation du Backend](#installation-du-backend)
3. [Installation du Frontend](#installation-du-frontend)
4. [Vérification de l'installation](#vérification-de-linstallation)
5. [Problèmes courants](#problèmes-courants)

---

## 1. Prérequis

### Vérifier Python
```bash
python --version
# ou
python3 --version
```
**Version requise:** Python 3.8 ou supérieur

Si Python n'est pas installé, téléchargez-le depuis: https://www.python.org/downloads/

### Vérifier Node.js et npm
```bash
node --version
npm --version
```
**Versions requises:**
- Node.js: 14 ou supérieur
- npm: 6 ou supérieur

Si Node.js n'est pas installé, téléchargez-le depuis: https://nodejs.org/

---

## 2. Installation du Backend (Flask)

### Étape 1: Cloner ou télécharger le projet
```bash
cd data-processing-api/backend
```

### Étape 2: Créer un environnement virtuel

**Sur Windows:**
```bash
python -m venv venv
```

**Sur macOS/Linux:**
```bash
python3 -m venv venv
```

### Étape 3: Activer l'environnement virtuel

**Sur Windows (CMD):**
```bash
venv\Scripts\activate
```

**Sur Windows (PowerShell):**
```bash
venv\Scripts\Activate.ps1
```

**Sur macOS/Linux:**
```bash
source venv/bin/activate
```

Vous devriez voir `(venv)` apparaître au début de votre ligne de commande.

### Étape 4: Installer les dépendances

```bash
pip install -r requirements.txt
```

Cela installera:
- Flask 3.0.0
- Flask-CORS 4.0.0
- pandas 2.1.4
- numpy 1.26.2
- scikit-learn 1.3.2
- openpyxl 3.1.2
- xlrd 2.0.1
- Werkzeug 3.0.1

### Étape 5: Vérifier l'installation

```bash
pip list
```

Vous devriez voir toutes les bibliothèques listées.

### Étape 6: Lancer le serveur Flask

```bash
python app.py
```

**Résultat attendu:**
```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://0.0.0.0:5000
```

Le serveur backend est maintenant accessible sur `http://localhost:5000`

---

## 3. Installation du Frontend (React)

### Étape 1: Ouvrir un nouveau terminal

Gardez le terminal du backend ouvert et en cours d'exécution.

### Étape 2: Naviguer vers le dossier frontend

```bash
cd data-processing-api/frontend
```

### Étape 3: Installer les dépendances

```bash
npm install
```

Cela installera:
- react 18.2.0
- react-dom 18.2.0
- axios 1.6.2
- react-dropzone 14.2.3
- recharts 2.10.3
- react-scripts 5.0.1

**Note:** L'installation peut prendre quelques minutes.

### Étape 4: Lancer l'application React

```bash
npm start
```

**Résultat attendu:**
```
Compiled successfully!

You can now view data-processing-frontend in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://192.168.x.x:3000
```

Votre navigateur devrait s'ouvrir automatiquement sur `http://localhost:3000`

---

## 4. Vérification de l'installation

### Test 1: Vérifier le Backend

Ouvrez un navigateur et allez sur:
```
http://localhost:5000/api/health
```

**Réponse attendue:**
```json
{
  "status": "ok",
  "message": "API is running"
}
```

### Test 2: Vérifier le Frontend

L'application devrait être visible sur `http://localhost:3000` avec:
- Un titre "API de Traitement de Données"
- Une zone de glisser-déposer pour uploader des fichiers
- Des étapes de progression (1-4)

### Test 3: Tester l'upload

1. Préparez un fichier CSV de test (par exemple: `test.csv`)
2. Glissez-déposez le fichier dans la zone prévue
3. Cliquez sur "Analyser le fichier"
4. Vérifiez que l'analyse s'affiche correctement

---

## 5. Problèmes Courants

### Problème 1: "Python n'est pas reconnu"

**Solution Windows:**
1. Ajoutez Python au PATH système
2. Réinstallez Python en cochant "Add Python to PATH"

**Solution macOS/Linux:**
```bash
# Utilisez python3 au lieu de python
python3 -m venv venv
```

### Problème 2: "pip n'est pas reconnu"

**Solution:**
```bash
python -m pip install -r requirements.txt
```

### Problème 3: Erreur lors de l'installation des packages Python

**Solution:**
```bash
# Mettez à jour pip
pip install --upgrade pip

# Réessayez l'installation
pip install -r requirements.txt
```

### Problème 4: "npm n'est pas reconnu"

**Solution:**
1. Vérifiez que Node.js est installé
2. Redémarrez votre terminal
3. Ajoutez Node.js au PATH si nécessaire

### Problème 5: Port 5000 ou 3000 déjà utilisé

**Solution Backend (port 5000):**

Modifiez la dernière ligne de `backend/app.py`:
```python
app.run(debug=True, host='0.0.0.0', port=5001)  # Changez 5000 en 5001
```

Puis mettez à jour l'URL dans `frontend/src/components/`:
```javascript
const API_URL = 'http://localhost:5001/api';  // Changez 5000 en 5001
```

**Solution Frontend (port 3000):**

Créez un fichier `.env` dans `frontend/`:
```
PORT=3001
```

### Problème 6: CORS Error

**Symptôme:**
```
Access to XMLHttpRequest at 'http://localhost:5000/api/analyze' from origin 'http://localhost:3000' has been blocked by CORS policy
```

**Solution:**

Vérifiez que Flask-CORS est bien installé:
```bash
pip install flask-cors
```

Et que cette ligne est présente dans `app.py`:
```python
from flask_cors import CORS
CORS(app)
```

### Problème 7: Module non trouvé (Backend)

**Symptôme:**
```
ModuleNotFoundError: No module named 'pandas'
```

**Solution:**
```bash
# Vérifiez que l'environnement virtuel est activé
# Vous devriez voir (venv) au début de la ligne de commande

# Réinstallez les dépendances
pip install -r requirements.txt
```

### Problème 8: Module non trouvé (Frontend)

**Symptôme:**
```
Cannot find module 'axios'
```

**Solution:**
```bash
# Supprimez node_modules et package-lock.json
rm -rf node_modules package-lock.json

# Réinstallez
npm install
```

### Problème 9: L'application React ne démarre pas

**Solution:**
```bash
# Nettoyez le cache
npm cache clean --force

# Réinstallez
rm -rf node_modules package-lock.json
npm install

# Redémarrez
npm start
```

### Problème 10: Erreurs de permission (macOS/Linux)

**Solution:**
```bash
# Utilisez sudo pour l'installation globale
sudo npm install -g npm

# Ou changez les permissions du dossier npm
sudo chown -R $USER /usr/local/lib/node_modules
```

---

## 6. Scripts de Lancement Rapide

### Windows

Créez `start-backend.bat`:
```batch
@echo off
cd backend
call venv\Scripts\activate
python app.py
```

Créez `start-frontend.bat`:
```batch
@echo off
cd frontend
npm start
```

### macOS/Linux

Créez `start-backend.sh`:
```bash
#!/bin/bash
cd backend
source venv/bin/activate
python app.py
```

Créez `start-frontend.sh`:
```bash
#!/bin/bash
cd frontend
npm start
```

Rendez-les exécutables:
```bash
chmod +x start-backend.sh start-frontend.sh
```

---

## 7. Configuration pour la Production

### Backend

Créez un fichier `.env`:
```
FLASK_ENV=production
SECRET_KEY=votre_clé_secrète_ici
```

Modifiez `app.py`:
```python
if __name__ == '__main__':
    app.run(debug=False, host='0.0.0.0', port=5000)
```

### Frontend

```bash
npm run build
```

Cela créera un dossier `build/` avec les fichiers optimisés pour la production.

---

## 8. Support

Si vous rencontrez d'autres problèmes:

1. Vérifiez les logs d'erreur dans le terminal
2. Consultez la documentation officielle:
   - Flask: https://flask.palletsprojects.com/
   - React: https://react.dev/
   - Pandas: https://pandas.pydata.org/
3. Contactez le professeur BARRO pour assistance

---

**Bonne installation! 🚀**

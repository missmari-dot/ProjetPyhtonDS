# 📖 Guide Utilisateur - API de Traitement de Données

## Table des matières
1. [Introduction](#introduction)
2. [Démarrage rapide](#démarrage-rapide)
3. [Utilisation détaillée](#utilisation-détaillée)
4. [Options de traitement](#options-de-traitement)
5. [Interprétation des résultats](#interprétation-des-résultats)
6. [Bonnes pratiques](#bonnes-pratiques)
7. [FAQ](#faq)

---

## 1. Introduction

Cette application vous permet de nettoyer et normaliser automatiquement vos fichiers de données sans avoir besoin d'écrire du code. Elle est particulièrement utile pour préparer des données avant une analyse ou un projet de Machine Learning.

### Que fait cette application?

✅ **Analyse vos données**: Détecte automatiquement les problèmes de qualité  
✅ **Nettoie vos données**: Traite les valeurs manquantes, aberrantes et les doublons  
✅ **Normalise vos données**: Standardise les valeurs numériques  
✅ **Exporte vos données**: Fournit un fichier nettoyé prêt à l'emploi

---

## 2. Démarrage rapide

### Workflow en 4 étapes:

```
1. UPLOAD → 2. ANALYSE → 3. TRAITEMENT → 4. TÉLÉCHARGEMENT
```

#### Étape 1: Upload (30 secondes)
- Glissez votre fichier dans la zone prévue
- Ou cliquez pour sélectionner un fichier
- Formats acceptés: CSV, Excel (.xlsx, .xls), JSON, XML

#### Étape 2: Analyse (automatique)
- Cliquez sur "Analyser le fichier"
- L'application détecte automatiquement les problèmes
- Consultez les statistiques affichées

#### Étape 3: Traitement (1 minute)
- Sélectionnez vos préférences de nettoyage
- Cliquez sur "Lancer le traitement"
- Attendez la fin du processus

#### Étape 4: Téléchargement (instantané)
- Consultez le rapport détaillé
- Cliquez sur "Télécharger le fichier traité"
- Votre fichier nettoyé est prêt!

---

## 3. Utilisation détaillée

### 3.1 Préparation de vos données

**Formats acceptés:**
- ✅ CSV (Comma-Separated Values)
- ✅ Excel (.xlsx, .xls)
- ✅ JSON (JavaScript Object Notation)
- ✅ XML (eXtensible Markup Language)

**Taille maximale:** 16 MB

**Structure recommandée:**
- Première ligne: noms des colonnes
- Lignes suivantes: données
- Une observation par ligne

**Exemple de fichier CSV bien structuré:**
```csv
ID,Name,Age,Salary,Department
1,Alice,25,50000,IT
2,Bob,30,60000,HR
3,Charlie,28,55000,Finance
```

### 3.2 Upload du fichier

**Méthode 1: Glisser-Déposer**
1. Ouvrez votre explorateur de fichiers
2. Localisez votre fichier
3. Glissez-le dans la zone bleue de l'application
4. Relâchez le bouton de la souris

**Méthode 2: Sélection manuelle**
1. Cliquez sur la zone bleue
2. Naviguez dans vos dossiers
3. Sélectionnez votre fichier
4. Cliquez sur "Ouvrir"

**Vérification:**
- ✅ Le nom du fichier s'affiche
- ✅ La taille du fichier est indiquée
- ✅ Un message de confirmation vert apparaît

### 3.3 Analyse des données

Après avoir cliqué sur "Analyser le fichier", vous verrez:

**Statistiques générales:**
- 📊 Nombre de lignes (observations)
- 📊 Nombre de colonnes (variables)
- 📊 Valeurs manquantes totales
- 📊 Doublons détectés
- 📊 Colonnes numériques
- 📊 Valeurs aberrantes

**Détails par colonne:**
- Nom de la colonne
- Type de données (numérique/catégorique)
- Nombre de valeurs manquantes
- Nombre de valeurs aberrantes

**Aperçu des données:**
- Les 5 premières lignes de votre fichier
- Permet de vérifier que le fichier a été bien lu

### 3.4 Configuration du traitement

#### Option 1: Stratégie pour les valeurs manquantes

**Moyenne (Mean)** - Par défaut
- ✅ Recommandé pour: Données normalement distribuées
- ⚠️ Sensible aux valeurs extrêmes
- Exemple: Age manquant → Remplacé par l'âge moyen

**Médiane (Median)**
- ✅ Recommandé pour: Données avec valeurs extrêmes
- ✅ Robuste aux outliers
- Exemple: Salaire manquant → Remplacé par le salaire médian

**Mode**
- ✅ Recommandé pour: Données catégoriques
- Exemple: Ville manquante → Remplacée par la ville la plus fréquente

**Supprimer (Drop)**
- ⚠️ Attention: Réduit le nombre de lignes
- Exemple: Ligne avec valeur manquante → Ligne supprimée

#### Option 2: Méthode de détection des valeurs aberrantes

**IQR (Interquartile Range)** - Par défaut
- Détecte les valeurs en dehors de [Q1-1.5×IQR, Q3+1.5×IQR]
- ✅ Recommandé pour: Données asymétriques
- Moins sensible que Z-Score

**Z-Score**
- Détecte les valeurs avec |z-score| > 3
- ✅ Recommandé pour: Données normalement distribuées
- Plus strict que IQR

#### Option 3: Action sur les valeurs aberrantes

**Limiter (Cap)** - Par défaut
- Remplace les valeurs aberrantes par les bornes acceptables
- ✅ Conserve toutes les observations
- Exemple: Salaire = 999999 → Salaire = 150000 (borne supérieure)

**Supprimer (Remove)**
- Supprime les lignes contenant des valeurs aberrantes
- ⚠️ Réduit le nombre de lignes
- Exemple: Ligne avec outlier → Ligne supprimée

#### Option 4: Méthode de normalisation

**Standardisation (Z-score)** - Par défaut
- Transforme les données: moyenne = 0, écart-type = 1
- ✅ Recommandé pour: Algorithmes sensibles à l'échelle (SVM, KNN)
- Formule: z = (x - μ) / σ

**Min-Max Scaling**
- Transforme les données dans l'intervalle [0, 1]
- ✅ Recommandé pour: Réseaux de neurones
- Formule: x_scaled = (x - min) / (max - min)

#### Option 5: Format de sortie

**CSV** - Par défaut
- Format universel
- Compatible avec tous les logiciels
- Taille de fichier réduite

**Excel (.xlsx)**
- Compatible avec Microsoft Excel
- Formatage préservé
- Taille de fichier plus grande

**JSON**
- Format pour développeurs
- Facile à parser en JavaScript/Python
- Structure hiérarchique

### 3.5 Lancement du traitement

1. Vérifiez vos options
2. Cliquez sur "Lancer le traitement"
3. Attendez (10-60 secondes selon la taille)

**Pendant le traitement:**
- Une barre de progression s'affiche
- Les étapes sont listées:
  - ✅ Traitement des valeurs manquantes
  - ✅ Détection et traitement des valeurs aberrantes
  - ✅ Suppression des doublons
  - ✅ Normalisation des données

### 3.6 Téléchargement du résultat

**Rapport final:**
- Statistiques avant/après
- Détails de chaque étape
- Nombre de modifications

**Téléchargement:**
1. Cliquez sur "Télécharger le fichier traité"
2. Choisissez l'emplacement de sauvegarde
3. Le fichier est prêt à l'emploi!

**Nom du fichier:**
```
nom_original_processed_YYYYMMDD_HHMMSS.extension
```

---

## 4. Options de traitement

### Tableau récapitulatif

| Problème | Options disponibles | Recommandation |
|----------|---------------------|----------------|
| Valeurs manquantes | Mean, Median, Mode, Drop | Mean pour données normales, Median pour outliers |
| Valeurs aberrantes | IQR Cap, IQR Remove, Z-score Cap, Z-score Remove | IQR Cap pour conserver les données |
| Normalisation | Standard, Min-Max | Standard pour ML classique, Min-Max pour Deep Learning |

### Cas d'usage

**Cas 1: Données avec peu de problèmes**
```
✅ Valeurs manquantes: Mean
✅ Valeurs aberrantes: IQR Cap
✅ Normalisation: Standard
```

**Cas 2: Données avec beaucoup de valeurs extrêmes**
```
✅ Valeurs manquantes: Median
✅ Valeurs aberrantes: IQR Remove
✅ Normalisation: Standard
```

**Cas 3: Préparation pour Deep Learning**
```
✅ Valeurs manquantes: Mean
✅ Valeurs aberrantes: IQR Cap
✅ Normalisation: Min-Max
```

---

## 5. Interprétation des résultats

### 5.1 Statistiques finales

**Lignes supprimées**
- Résultat de: Suppression de doublons + Suppression d'outliers (si Remove)
- Impact: Si > 10% des lignes, considérez une stratégie moins stricte

**Colonnes normalisées**
- Toutes les colonnes numériques sont normalisées
- Les colonnes catégoriques restent inchangées

### 5.2 Rapport détaillé

**Étape 1: Traitement des valeurs manquantes**
- Nombre total traité
- Détail par colonne
- Méthode utilisée

**Étape 2: Traitement des valeurs aberrantes**
- Nombre total détecté
- Détail par colonne
- Action appliquée

**Étape 3: Traitement des doublons**
- Nombre de doublons
- Nombre de lignes supprimées

**Étape 4: Normalisation**
- Colonnes normalisées
- Méthode utilisée

### 5.3 Vérification de la qualité

**Critères de qualité:**
- ✅ 0 valeur manquante
- ✅ 0 doublon
- ✅ Valeurs aberrantes traitées
- ✅ Données normalisées

**Vérifications à faire après téléchargement:**
1. Ouvrez le fichier dans Excel/votre logiciel préféré
2. Vérifiez que les données sont cohérentes
3. Vérifiez que le nombre de lignes est acceptable
4. Vérifiez les valeurs normalisées (entre -3 et 3 pour Standard, 0 et 1 pour Min-Max)

---

## 6. Bonnes pratiques

### Avant le traitement

✅ **Sauvegardez votre fichier original**
- Toujours conserver une copie de sauvegarde

✅ **Comprenez vos données**
- Examinez le fichier avant l'upload
- Identifiez les colonnes importantes

✅ **Vérifiez la structure**
- Première ligne = noms de colonnes
- Pas de lignes vides
- Format cohérent

### Pendant le traitement

✅ **Examinez l'analyse**
- Vérifiez les statistiques
- Identifiez les colonnes problématiques

✅ **Choisissez les bonnes options**
- Adaptez selon vos besoins
- Testez différentes configurations si nécessaire

### Après le traitement

✅ **Vérifiez le résultat**
- Ouvrez le fichier traité
- Vérifiez la cohérence

✅ **Comparez avec l'original**
- Nombre de lignes
- Valeurs moyennes
- Distribution

✅ **Documentez vos choix**
- Notez les options utilisées
- Gardez le rapport

---

## 7. FAQ

**Q: Quelle est la taille maximale de fichier acceptée?**
R: 16 MB. Pour les fichiers plus grands, découpez-les en plusieurs parties.

**Q: Mes données catégoriques sont-elles normalisées?**
R: Non, seules les colonnes numériques sont normalisées. Les colonnes de texte restent inchangées.

**Q: Que faire si j'ai trop de lignes supprimées?**
R: Utilisez "Cap" au lieu de "Remove" pour les outliers, et "Mean/Median/Mode" au lieu de "Drop" pour les valeurs manquantes.

**Q: Puis-je annuler le traitement?**
R: Non, mais vous avez toujours votre fichier original. Recommencez avec de nouvelles options si nécessaire.

**Q: Les dates sont-elles traitées correctement?**
R: Les dates sous forme de texte ne sont pas modifiées. Convertissez-les en timestamps numériques si nécessaire.

**Q: Combien de temps prend le traitement?**
R: Généralement 10-60 secondes selon la taille du fichier.

**Q: Puis-je traiter plusieurs fichiers en même temps?**
R: Non, traitez les fichiers un par un.

**Q: Le fichier traité a le même nom que l'original?**
R: Non, il inclut "_processed" et un timestamp pour éviter d'écraser l'original.

**Q: Mes données sont-elles sécurisées?**
R: Les fichiers sont stockés temporairement sur le serveur local et supprimés après traitement.

**Q: Que signifie "IQR"?**
R: Interquartile Range - la différence entre le 3ème et 1er quartile des données.

**Q: Que signifie "Z-score"?**
R: Le nombre d'écarts-types par rapport à la moyenne.

**Q: Puis-je utiliser cette application pour des données médicales/financières sensibles?**
R: Pour des données sensibles, consultez votre responsable de sécurité. Cette version est pour l'éducation.

---

## 8. Support et Contact

**Questions techniques:**
- Consultez le fichier README.md
- Consultez le fichier INSTALL.md pour les problèmes d'installation

**Questions académiques:**
- Contactez le Professeur BARRO
- Consultez vos collègues de classe

**Rapporter un bug:**
- Notez les étapes pour reproduire le problème
- Capturez l'erreur affichée
- Contactez les développeurs

---

**Bon traitement de données! 📊✨**

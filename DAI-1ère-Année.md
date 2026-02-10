Voici un guide complet pour créer et remplir le **Wiki** de votre dépôt GitHub pour le projet **JS-SQL Studio** (ou AtlasShop).

Le Wiki GitHub est un excellent endroit pour documenter l'installation, l'utilisation et les commandes SQL supportées pour vos étudiants.

---

### Partie 1 : Comment créer le Wiki sur GitHub

1.  Allez sur la page de votre dépôt (Repository) GitHub.
2.  Dans la barre de navigation en haut (juste à côté de "Issues", "Pull requests"), cliquez sur l'onglet **Wiki**.
3.  Si c'est la première fois, cliquez sur le bouton **Create the first page** (ou "Create first page").
4.  Vous verrez un éditeur de texte. Choisissez le nom du fichier (ex: `Home`).
5.  Collez le contenu Markdown que je vous prépare ci-dessous.
6.  Cliquez sur **Save page**.

---

### Partie 2 : Le Contenu du Wiki (À Copier-Coller)

Voici un modèle de documentation prêt à l'emploi, rédigé en Markdown (le langage de formatage de GitHub). Il couvre l'installation, l'utilisation et les commandes disponibles.

```markdown
# JS-SQL Studio 🛠️

**JS-SQL Studio** est un simulateur de base de données relationnelle fonctionnant entièrement dans le navigateur (Client-Side). Il permet d'exécuter des requêtes SQL sans installer de serveur (MySQL, PostgreSQL, etc.).

Ce projet a été développé comme outil pédagogique pour les étudiants en développement web (BTS DAI).

![Version](https://img.shields.io/badge/version-1.0-blue)
![Technologies](https://img.shields.io/badge/HTML-CSS-JS-yellow)

---

## 🚀 Démarrage Rapide

Aucune installation n'est requise !

1.  Téléchargez le fichier `index.html` (ou `sql_studio.html`).
2.  Ouvrez-le simplement avec votre navigateur web (Chrome, Firefox, Edge).
3.  Le simulateur se charge avec une base de données de démonstration (Clients et Commandes au Maroc).

---

## 💻 Commandes SQL Supportées

Le moteur SQL simplifié supporte les commandes standard suivantes :

### 1. Sélection de données (SELECT)
```sql
-- Sélectionner toutes les colonnes
SELECT * FROM clients;

-- Sélectionner des colonnes spécifiques
SELECT nom, ville FROM clients;

-- Ordonner les résultats
SELECT * FROM commandes ORDER BY prix DESC;

-- Limiter le nombre de résultats
SELECT * FROM clients LIMIT 2;
```

### 2. Filtrage (WHERE)
Les opérateurs supportés sont : `=`, `!=`, `>`, `<`, `>=`, `<=`.

```sql
-- Filtrer par texte (attention aux guillemets simples)
SELECT * FROM clients WHERE ville = 'Casablanca';

-- Filtrer par nombre
SELECT * FROM commandes WHERE prix > 2000;
```

### 3. Manipulation de données (DML)
Vous pouvez modifier la base de données en mémoire (les changements sont perdus si vous rafraîchissez la page).

```sql
-- Insérer une nouvelle ligne
INSERT INTO commandes (id, produit, prix) VALUES (105, 'Tablette', 3000);

-- Mettre à jour des lignes
UPDATE clients SET age = 30 WHERE nom = 'Alami';

-- Supprimer des lignes
DELETE FROM clients WHERE id = 5;
```

### 4. Structure (DDL)
```sql
-- Créer une nouvelle table
CREATE TABLE produits (id INT, nom VARCHAR, prix DECIMAL);

-- Supprimer une table
DROP TABLE produits;
```

---

## 📊 Structure de la Base de Données (Démo)

Le projet est livré avec un jeu de données fictives adaptées au contexte marocain (AtlasShop) :

### Table : `clients`
| id | nom | prenom | ville | age |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Alami | Ahmed | Casablanca | 28 |
| 2 | Bennani | Sara | Rabat | 24 |
| ... | ... | ... | ... | ... |

### Table : `commandes`
| id | client_id | produit | prix | statut |
| :--- | :--- | :--- | :--- | :--- |
| 101 | 1 | Samsung Galaxy | 4500.00 | Livré |
| 102 | 2 | Laptop HP | 7200.50 | En cours |
| ... | ... | ... | ... | ... |

---

## 🛠️ Stack Technique

*   **HTML5** : Structure sémantique.
*   **CSS3** : Flexbox pour le layout, variables CSS pour le thème sombre.
*   **JavaScript (ES6+)** :
    *   Parsing de chaînes de caractères (Regex).
    *   Manipulation de tableaux : `filter()`, `map()`, `sort()`.
    *   Manipulation du DOM dynamique.

---

## 📝 Auteurs

*   **Développement** : Mr Z MESSGHATI / Classe BTS DAI
*   **Année** : 2025-2026
```

---

### Partie 3 : Astuces pour un Wiki Pro

1.  **La barre latérale (Sidebar) :**
    Sur GitHub, les fichiers Wiki commencent par un slash `/` deviennent des éléments de menu.
    *   Créez une page `Home` (Accueil).
    *   Créez une page `SQL-Guide` et nommez le fichier `/SQL-Guide`.
    *   Ainsi, une barre latérale s'affichera automatiquement à gauche de votre Wiki avec ces liens.

2.  **Ajouter des images :**
    Vous pouvez faire des captures d'écran de votre application.
    *   Uploadez les images dans le dépôt (onglet "Code" -> bouton "Upload files").
    *   Dans le Wiki, utilisez cette syntaxe :
        `![Ma capture d'écran](images/screenshot.png)`

3.  **Sidebar personnalisée (Sidebar.md) :**
    Pour contrôler exactement l'ordre des liens dans la barre latérale, créez un fichier nommé `_Sidebar`. Le contenu de ce fichier sera utilisé comme menu de navigation permanent.

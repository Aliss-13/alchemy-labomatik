# 🧪 ALCHEMY LAB-O-MATIK     (A-LAB pour les intimes.)

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)
![Tests](https://img.shields.io/badge/Tests-34%20passed-brightgreen)
![CLI](https://img.shields.io/badge/Interface-CLI-purple)
![Pytest](https://img.shields.io/badge/Testing-Pytest-0A9EDC?logo=pytest)

<p align="center"><strong>« L'ordre n'est pas l'ennemi du chaos. Il est l'infrastructure qui lui permet d'atteindre son plein potentiel. »</strong></p>
<p align="center">
  <img src="comment fabriquer du gasoil avec son thermomix.jpg" width="350" alt="Illustration readme">
</p>

## 🎮 Présentation du projet

**ALCHEMY LAB-O-MATIK (A-LAB)** est un jeu de gestion et d'expérimentation alchimique en terminal, développé en **Python** et reposant sur une base de données relationnelle **SQLite**.

Ce projet associe développement logiciel, modélisation de données, implémentation de règles métier, algorithmique et tests automatisés au sein d'une application interactive.

Le joueur incarne un alchimiste chargé de découvrir des recettes, de fabriquer des préparations et de développer son laboratoire.

Pour progresser, il devra explorer des portails, récolter des ingrédients aux propriétés mystérieuses, expérimenter différentes combinaisons et améliorer son matériel.

Mais l'alchimie n'est pas qu'une affaire de science occulte : entre les fournisseurs douteux de Flamel Industries, les campagnes publicitaires invasives et les exigences commerciales de la Youtique©, le laboratoire devra également composer avec les absurdités du monde de l'entreprise.

## 💻 Compétences techniques mises en œuvre

| Domaine | Mise en œuvre |
|---|---|
| Python | Programmation modulaire, structures de données, gestion des exceptions |
| SQL / SQLite | Modélisation relationnelle, jointures, agrégations, opérations CRUD |
| Architecture logicielle | Séparation de l'accès aux données, de la logique métier et de l'affichage |
| Algorithmique | Calcul des affinités, comparaison de signatures, identification de recettes |
| Gestion des données | Inventaires, ressources, équipements, transactions commerciales |
| Persistance | Sauvegarde SQLite et séparation de la base modèle des données utilisateur |
| Qualité logicielle | Tests unitaires, tests d'intégration et tests paramétrés avec Pytest |
| Gestion de versions | Git, GitHub et historique de développement |
| Distribution | Gestion des ressources et compatibilité avec PyInstaller |

## ⚗️ Fonctionnalités principales

### 🌀 Exploration des portails

- Explorer différents portails pour récolter des ingrédients.
- Découvrir des ressources de raretés et d'affinités variées.
- Faire face à des événements aléatoires au cours des explorations.

### 🧪 Laboratoire

- Expérimenter des mélanges d'ingrédients avec différents instruments.
- Exploiter les affinités alchimiques pour découvrir de nouvelles recettes.
- Consulter les indices de découverte dans le carnet de laboratoire.

### 🧫 La Popotte

- Fabriquer des potions, élixirs et pentagrammes à partir des recettes découvertes.
- Utiliser les ingrédients, produits intermédiaires et équipements requis.
- Conserver les créations dans l'inventaire ou les destiner à la vente.

### 🥽 La Fonderie

- Fabriquer des instruments de mélange, des feux et des creusets.
- Débloquer progressivement de nouveaux équipements.
- Développer les capacités de fabrication du laboratoire.

### 🌐 FlamelXpress©

- Acheter les contenants nécessaires aux préparations.
- Découvrir les offres et publicités de l'incontournable fournisseur alchimique.

### 📓 Inventaire et matériel

- Consulter les ingrédients, contenants et produits fabriqués.
- Gérer les ressources disponibles pour les expérimentations et la fabrication.
- Consulter les instruments, creusets et feux manufacturés.

### 🐍 La Youtique©

- Gérer les produits destinés à la vente.
- Transférer les préparations entre l'inventaire et la boutique.
- Générer des revenus grâce aux ventes.
- Consulter les statistiques commerciales : chiffre d'affaires, quantités vendues et classement des produits.

### 📈 Progression et objectifs

Le jeu propose un suivi détaillé de la progression du joueur :

- **Découvertes alchimiques :** statistiques sur les recettes découvertes, réparties selon la complexité des mélanges.
- **Fabrication :** suivi des préparations déjà réalisées et de celles restant à fabriquer.
- **Exploration :** suivi des ingrédients débloqués et de ceux qui n'ont jamais été récoltés.
- **Objectifs de victoire :** accomplissements à débloquer pour progresser vers la réussite du laboratoire.
- **Hauts faits commerciaux :** défis consistant à commercialiser des collections de préparations spécifiques.

Les objectifs affichent leur état d'avancement et permettent au joueur de consulter sa progression sans révéler les recettes qu'il n'a pas encore découvertes.

## 🕹️ Comment jouer

Le jeu se contrôle entièrement au clavier, à travers des menus numérotés.

1. **Explorez les portails** pour récolter vos premiers ingrédients.
2. **Rendez-vous au laboratoire** pour expérimenter des mélanges et découvrir des recettes.
3. **Fabriquez de nouveaux équipements** afin d'améliorer vos possibilités d'expérimentation.
4. **Préparez vos créations** dans la Popotte, en réunissant les ressources nécessaires.
5. **Développez votre activité commerciale** avec la Youtique©.
6. **Accomplissez les objectifs** pour progresser dans votre carrière d'alchimiste.

La progression est enregistrée dans une base de données SQLite. Une option du menu principal permet également de réinitialiser la partie.

## 🚀 Installation et lancement

### Prérequis

- Python 3 (projet testé avec Python 3.14.4).
- SQLite, accessible via le module `sqlite3` de la bibliothèque standard de Python.
- Git, pour cloner le dépôt.

### Récupération du projet

```bash
git clone https://github.com/Aliss-13/alchemy-labomatik.git
cd alchemy-labomatik
```

### Lancement depuis le code source

```bash
python main.py
```

### Initialisation et sauvegarde

Lors du premier lancement, le programme :

1. Vérifie l'existence de la base de données utilisateur `database.db`.
2. Crée cette base à partir de `database_template.db` si nécessaire.
3. Établit la connexion SQLite et active les contraintes de clés étrangères.
4. Crée les tables manquantes et initialise les données nécessaires au joueur.
5. Affiche le menu principal.

La progression du joueur est conservée dans `database.db`.

Cette base est générée localement et exclue du versionnement Git afin de séparer les données utilisateur des ressources distribuées avec le logiciel.

---

# 🔧 SOUS LE CAPOT

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Développement de l'application et logique métier |
| SQLite | Stockage et exploitation des données relationnelles |
| Pytest | Tests automatisés |
| Git / GitHub | Gestion de versions |
| PyInstaller | Distribution sous forme d'exécutable |
| Markdown | Documentation du projet |

## 🏗️ Architecture logicielle

Le projet repose sur une organisation modulaire permettant de séparer les différentes responsabilités de l'application :

- **Accès aux données :** opérations de lecture et de modification de la base SQLite.
- **Logique métier :** exploration, expérimentation, fabrication, inventaire, commerce et progression.
- **Présentation :** affichage des informations et interactions avec le joueur dans le terminal.
- **Initialisation :** préparation de la base de données et de l'état du joueur.
- **Tests :** validation automatisée des comportements attendus.

## 🗄️ Architecture de la base de données

Le jeu utilise une base de données relationnelle SQLite pour gérer :

- Les ingrédients et leurs affinités alchimiques.
- Les recettes et les préparations.
- Les équipements et les contenants.
- Les inventaires.
- Les découvertes et les indices.
- Les ventes et les statistiques commerciales.
- La progression du joueur.

Les contraintes de clés étrangères sont activées lors de la connexion SQLite afin de contribuer à l'intégrité référentielle des données.

### Schéma relationnel

![Schéma relationnel de la base de données](sql%20map.png)

### Séparation des données

| Fichier | Rôle | Versionné |
|---|---|---|
| `database_template.db` | Base modèle distribuée avec le projet | Oui |
| `database.db` | Base de sauvegarde du joueur | Non |
| `database_backup.sql` | Sauvegarde SQL | Oui |

Cette séparation permet de distribuer une base initiale commune tout en préservant les données propres à chaque utilisateur.

## 🧠 Algorithmique et logique métier

### Moteur de découverte alchimique

Le laboratoire repose sur un système d'expérimentation permettant de découvrir des recettes à partir des affinités des ingrédients sélectionnés.

Le processus comprend notamment :

1. La sélection des ingrédients disponibles dans l'inventaire.
2. La vérification des quantités et des contraintes de mélange.
3. Le calcul des affinités du mélange.
4. La génération d'une signature d'affinités.
5. La comparaison de cette signature avec les recettes et les indices.
6. L'identification et l'enregistrement des nouvelles découvertes.

Le système distingue les correspondances exactes avec les recettes et les correspondances partielles permettant d'obtenir des indices.

### Gestion des ressources

Les mécanismes de gestion des ressources comprennent :

- La récolte d'ingrédients.
- La vérification des quantités disponibles.
- L'ajout et la modification des éléments de l'inventaire.
- La consommation des ressources nécessaires à la fabrication.
- La gestion des équipements et des contenants.

### Exploitation des données commerciales

La boutique permet d'exploiter les données enregistrées en base afin de produire différents indicateurs :

- Chiffre d'affaires.
- Quantités vendues.
- Classement des produits.
- Suivi des objectifs commerciaux.

## 📁 Organisation du projet

```text
alchemy-labomatik/
├── database/
├── data_management/
├── display/
├── player_game/
│   └── game_functions/
├── tests/
├── .gitignore
├── comment fabriquer du gasoil avec son thermomix.jpg
├── database_backup.sql
├── database_template.db
├── main.py
├── menu.py
├── menu_data.py
├── readme.md
├── requirements-dev.txt
├── sql map.png
└── utils.py
```

| Élément | Responsabilité |
|---|---|
| `database/` | Création de la structure de la base de données |
| `data_management/` | Accès et gestion des données |
| `display/` | Fonctions d'affichage dans le terminal |
| `player_game/` | Mécaniques de jeu et logique métier |
| `game_functions/` | Initialisation, gestion du temps, état et réinitialisation de la partie |
| `tests/` | Tests automatisés |
| `main.py` | Point d'entrée de l'application |
| `menu.py` | Navigation dans les menus |
| `menu_data.py` | Données associées aux menus |
| `utils.py` | Fonctions utilitaires |
| `requirements-dev.txt` | Dépendances de développement |

## 🧪 Tests automatisés

Le projet dispose d'une suite de **34 tests automatisés** réalisés avec Pytest.

Les tests couvrent notamment :

- L'ajout d'ingrédients à l'inventaire.
- Le calcul des affinités alchimiques.
- La génération des signatures de mélanges.
- La comparaison des signatures avec les recettes et les indices.
- L'identification et la découverte de recettes.
- La validation des quantités disponibles.
- Les contraintes liées aux capacités de mélange.
- Les annulations, les cas limites et la gestion des exceptions.

La suite comprend des tests unitaires, des tests d'intégration et des tests paramétrés.

### Création d'un environnement virtuel

```bash
python -m venv .venv
```

Activation sous Windows (PowerShell) :

```powershell
.\.venv\Scripts\Activate.ps1
```

Activation sous Linux / macOS :

```bash
source .venv/bin/activate
```

### Installation des dépendances de développement

```bash
python -m pip install -r requirements-dev.txt
```

### Exécution des tests

```bash
python -m pytest -v
```

### Dernière validation

| Indicateur | Résultat |
|---|---|
| Date | 7 décembre 2026 |
| Environnement | Windows |
| Python | 3.14.4 |
| Pytest | 9.2.0 |
| Tests réussis | 34 / 34 |
| Échecs | 0 |
| Temps d'exécution | 0,73 seconde |

## 📦 Distribution

Le projet prévoit une distribution sous forme d'exécutable avec PyInstaller.

La gestion des chemins distingue :

- Le répertoire des ressources distribuées avec l'application.
- Le répertoire de l'exécutable.
- L'emplacement de la sauvegarde utilisateur.

Cette organisation permet d'adapter le fonctionnement de l'application à son lancement depuis le code source ou depuis un exécutable.

## 👩‍💻 À propos du projet

ALCHEMY LAB-O-MATIK est un projet personnel réalisé dans le cadre d'un apprentissage autonome du développement logiciel en Python et SQL.

Il a pour objectif de mettre en pratique la conception d'une application complète, depuis la modélisation des données jusqu'à l'implémentation des fonctionnalités, leur validation par des tests automatisés et leur distribution.

**Développement, conception de la base de données, game design et documentation : [Aliss-13](https://github.com/Aliss-13).**

---

*ALCHEMY LAB-O-MATIK — Parce que même l'alchimie nécessite une gestion rigoureuse des stocks.*
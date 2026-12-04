# Star Wars MVC

Site web dynamique sur l'univers Star Wars, réalisé en PHP avec une
architecture MVC et une base de données MySQL.
Projet réalisé dans le cadre du BTS SIO option SLAM.

## Fonctionnalités
- **CRUD complet** (lister, voir le détail, ajouter, modifier, supprimer) pour :
  - les films
  - les personnages (avec envoi d'image)
  - les vaisseaux
  - les planètes (avec envoi d'image)
  - les espèces (avec envoi d'image)
  - les affiliations
  - les utilisateurs
- **Recherche** de personnages par nom, prénom ou nom complet
- **Favoris** : un utilisateur peut ajouter ou retirer des personnages favoris
- **Commentaires** : lister, ajouter et supprimer des commentaires sur les personnages
- Page **404** pour une action inconnue

## Technologies
PHP, MySQL, HTML, CSS, XAMPP, phpMyAdmin, Visual Studio Code, Git

## Architecture MVC

| Dossier | Rôle |
|---|---|
| `config/` | Connexion à la base de données |
| `models/` | Requêtes SQL et accès aux données |
| `controllers/` | Logique du site, lien entre modèles et vues |
| `views/` | Affichage HTML/CSS (un dossier par entité) |
| `public/` | CSS et images envoyées (`public/uploads/`) |
| `index.php` | Point d'entrée : reçoit les requêtes et appelle le bon contrôleur |

### Exemple : affichage de la liste des personnages
1. L'utilisateur ouvre la page des personnages
2. `index.php` appelle le contrôleur correspondant
3. Le contrôleur demande les données au modèle
4. Le modèle exécute la requête SQL
5. Le contrôleur envoie les résultats à la vue, qui les affiche

## Base de données

Base : `starwars_db`

### Schéma relationnel

```mermaid
erDiagram
    ESPECE ||--o{ PERSONNAGE : "regroupe"
    PLANETE ||--o{ PERSONNAGE : "est la planète d'origine de"
    UTILISATEUR ||--o{ FAVORI : "ajoute"
    PERSONNAGE ||--o{ FAVORI : "est mis en favori dans"
    UTILISATEUR ||--o{ COMMENTAIRE : "écrit"
    PERSONNAGE ||--o{ COMMENTAIRE : "reçoit"

    PERSONNAGE {
        int id_personnage PK
        string nom
        string prenom
        date date_naissance
        string image
        int id_espece FK
        int id_planete FK
    }
    ESPECE {
        int id_espece PK
        string nom
        string description
        string image
    }
    PLANETE {
        int id_planete PK
        string nom
        string climat
        int population
        string image
    }
    UTILISATEUR {
        int id_user PK
        string pseudo
        string email
        string mot_de_passe
    }
    FAVORI {
        int id_user PK, FK
        int id_personnage PK, FK
    }
    COMMENTAIRE {
        int id_commentaire PK
        string contenu
        int id_user FK
        int id_personnage FK
    }
    FILM {
        int id_film PK
        string titre
        date date_sortie
        int episode
        string image_url
    }
    VAISSEAU {
        int id_vaisseau PK
        string nom
        string type
        int capacite
        string image
    }
    AFFILIATION {
        int id_affiliation PK
        string nom
    }
```

### Modèle relationnel

Clé primaire en **gras**, clé étrangère précédée de `#`.

- **espece** (**id_espece**, nom, description, image)
- **planete** (**id_planete**, nom, climat, population, image)
- **personnage** (**id_personnage**, nom, prenom, date_naissance, image, #id_espece, #id_planete)
  - `id_espece` référence `espece(id_espece)`
  - `id_planete` référence `planete(id_planete)`
- **utilisateur** (**id_user**, pseudo, email, mot_de_passe)
- **favori** (**#id_user**, **#id_personnage**)
  - `id_user` référence `utilisateur(id_user)`
  - `id_personnage` référence `personnage(id_personnage)`
- **commentaire** (**id_commentaire**, contenu, #id_user, #id_personnage)
  - `id_user` référence `utilisateur(id_user)`
  - `id_personnage` référence `personnage(id_personnage)`
- **film** (**id_film**, titre, date_sortie, episode, image_url)
- **vaisseau** (**id_vaisseau**, nom, type, capacite, image)
- **affiliation** (**id_affiliation**, nom)

Les tables `film`, `vaisseau` et `affiliation` ne sont liées à aucune autre table.

## Installation
1. Installer XAMPP et démarrer Apache et MySQL
2. Cloner le dépôt dans `C:/xampp/htdocs/` :
   ```bash
   git clone https://github.com/cazeauxnathan20-star/star-wars-mvc.git
   ```
3. Ouvrir phpMyAdmin et créer une base `starwars_db` avec les tables décrites ci-dessus
4. Vérifier les identifiants dans `config/database.php` (par défaut : `localhost`, port `3307`, utilisateur `root`, sans mot de passe)
5. Ouvrir `http://localhost/star-wars-mvc/`

## Utilisation

La navigation passe par le paramètre `action` dans l'URL, sous la forme `entité` + `Action` :

| URL | Effet |
|---|---|
| `index.php` | Page d'accueil |
| `index.php?action=personnageListe` | Liste des personnages |
| `index.php?action=personnageListe&search=Luke` | Recherche d'un personnage |
| `index.php?action=filmAjouter` | Formulaire d'ajout de film |
| `index.php?action=planeteDetail&id=1` | Détail d'une planète |

## Tests réalisés
| Test | Résultat attendu | Résultat |
|---|---|---|
| Affichage de la liste des personnages | Tous les éléments de la BDD s'affichent | OK |
| Navigation entre les sections | Chaque lien mène à la bonne page | OK |

## Auteur

Nathan Cazeaux

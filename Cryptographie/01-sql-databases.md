# Module 6.1 — Bases de données relationnelles et SQL

Notes de révision TryHackMe sur la structuration des données et l'interrogation SQL (exemple du café)[cite: 3].

## Structure d'une base de données

* **Base de données** : espace de stockage structuré qui permet de rechercher, compter et trier des données plus efficacement qu'un registre papier[cite: 3].
* **Table** : tableau contenant les données (ex. `Orders`, `Menu`)[cite: 3].
* **Colonne** : catégorie d'information (ex. `id`, `drink`, `price`, `time`)[cite: 3].
* **Ligne (Row)** : un enregistrement complet correspondant à une entrée (ex. une commande)[cite: 3].

## Requêtes SQL essentielles

| Action | Requête SQL | Explication |
| :--- | :--- | :--- |
| Tout afficher | `SELECT * FROM Orders;` | Récupère toutes les colonnes (`*`) de la table `Orders`[cite: 3]. |
| Choisir des colonnes | `SELECT drink, price FROM Orders;` | Affiche uniquement `drink` et `price`[cite: 3]. |
| Filtrer les lignes | `SELECT * FROM Orders WHERE drink = 'Coffee';` | Conserve les lignes respectant la condition (`'...'` pour les chaînes)[cite: 3]. |
| Trier (croissant) | `SELECT * FROM Orders ORDER BY price;` | Trie par défaut du plus petit au plus grand (ou A–Z)[cite: 3]. |
| Trier (décroissant) | `SELECT * FROM Orders ORDER BY price DESC;` | Inverse l'ordre de tri (du plus grand au plus petit)[cite: 3]. |
| Filtrer + trier | `SELECT * FROM Orders WHERE drink = 'Coffee' ORDER BY price DESC;` | Combine `WHERE` et `ORDER BY` dans une même requête[cite: 3]. |

## Point sécurité

Des modifications ou suppressions de commandes sans contrôle d'accès compromettent l'**intégrité** (données altérées) et la **disponibilité** (historique supprimé) de la base[cite: 3].

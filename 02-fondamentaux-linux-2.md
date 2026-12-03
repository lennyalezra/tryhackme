# 🐧 Linux Fundamentals Part 2 — Fiche Mémo

Synthèse pratique des commandes, arguments, répertoires système et permissions vus dans la room **Linux Fundamentals Part 2** sur TryHackMe.

---

## 1. Connexion à distance (SSH)

| Commande | Rôle | Détails pratiques |
| :--- | :--- | :--- |
| `ssh <utilisateur>@<IP>` | Se connecter à distance en ligne de commande à une machine Linux. | Accepter l'empreinte avec `yes` à la première connexion. Le mot de passe ne s'affiche pas à l'écran lors de la frappe. |

---

## 2. Arguments et options (`ls` et `man`)

Les arguments (*flags* / *switches*) s'ajoutent après une commande avec un tiret `-` pour modifier son comportement.

| Commande | Rôle | Ce qu'elle affiche |
| :--- | :--- | :--- |
| `ls -a` | Lister **tous** les fichiers et dossiers (`--all`). | Révèle les éléments **cachés** dont le nom commence par un point `.` (ex. `.secretfolder`). |
| `ls -l` | Lister au format détaillé (`--long`). | Affiche les permissions, le propriétaire, le groupe, la taille et la date de modification. |
| `man <commande>` | Ouvrir le manuel intégré d'une commande. | Affiche toutes les options disponibles (appuyer sur `q` pour quitter). |

---

## 3. Gestion des fichiers et dossiers (`touch`, `mkdir`, `cp`, `mv`, `rm`)

Il est possible d'indiquer un chemin complet directement dans ces commandes (ex. `mkdir Documents/Homework/Assignment1`) sans avoir à naviguer dossier par dossier.

| Commande | Signification | Rôle | Exemple |
| :--- | :--- | :--- | :--- |
| `touch <fichier>` | *Touch* | Crée un **fichier vide**. | `touch recipe` |
| `mkdir <dossier>` | *Make Directory* | Crée un **nouveau dossier**. | `mkdir mydirectory` |
| `cp <source> <dest>` | *Copy* | **Copie** un fichier vers un autre nom ou un autre dossier. | `cp note Documents/` |
| `mv <source> <dest>` | *Move* | **Déplace** un fichier/dossier ou le **renomme** sur place. | `mv recipe recipe2` |
| `rm <fichier>` | *Remove* | **Supprime** définitivement un fichier (pas de corbeille). | `rm recipe` |
| `rm -R <dossier>` | *Remove (Recursive)* | **Supprime** un dossier et tout son contenu. | `rm -R mydirectory` |

---

## 4. Répertoires principaux de l'arborescence Linux

L'arborescence commence à la racine **`/`** (*root*).

| Répertoire | Signification | Contenu et utilité |
| :--- | :--- | :--- |
| **`/`** | *Root* (Racine) | Sommet du système de fichiers contenant tous les autres dossiers. |
| **`/etc`** | *Etcetera* | Fichiers de configuration du système et des programmes (ex. fichier `sudoers`). |
| **`/var`** | *Variable data* | Données variables écrites/lues fréquemment par les services (journaux dans `/var/log`, bases de données). |
| **`/root`** | Dossier de `root` | Répertoire personnel du super-administrateur `root` (n'est pas dans `/home/root`). |
| **`/tmp`** | *Temporary* | Fichiers temporaires vidés au redémarrage. **Tout utilisateur** peut y écrire et y lire. |

---

## 5. Permissions, groupes et changement d'utilisateur (`su`)

### Les 3 permissions de base (`ls -l`)
Chaque fichier/dossier possède un **propriétaire** (*owner*) et un **groupe** (*group*) avec des droits distincts :
* **`r` (Read) :** Lire le contenu du fichier (ou lister le dossier).
* **`w` (Write) :** Modifier le fichier (ou ajouter/supprimer dans le dossier).
* **`x` (Execute) :** Exécuter le fichier comme programme/script (ou entrer dans le dossier avec `cd`).

### Basculer vers un autre compte utilisateur
| Commande | Rôle | Détails pratiques |
| :--- | :--- | :--- |
| `su -l <utilisateur>` | *Substitute User (Login)* | Change d'utilisateur dans le terminal en chargeant son environnement complet et son dossier personnel. |

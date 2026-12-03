# 🐧 Les Fondamentaux de Linux (Partie 1)

| Détail | Information |
| :--- | :--- |
| **Plateforme** | TryHackMe |
| **Module** | Les Fondamentaux de Linux |
| **Niveau** | Débutant  |
| **Date** | 3 décembre 2026 |
| **Objectif** | Interagir avec un système Linux en ligne de commande (terminal) pour naviguer, rechercher et manipuler des fichiers. |

---

## 1. Commandes de base et Navigation

| Catégorie | Commande | Ce qu'elle fait / Explication | Exemple utilisé |
| :--- | :--- | :--- | :--- |
| **Compte** | `whoami` | Affiche le nom de l'utilisateur actuellement connecté (permets de connaître ses droits sur la machine). | `whoami` |
| **Affichage** | `echo <texte>` | Affiche un texte précis dans le terminal (utiliser des guillemets s'il y a plusieurs mots ou des espaces). | `echo "TryHackMe"` |
| **Navigation** | `pwd` | *Print Working Directory* — Affiche le chemin complet du dossier actuel (« Où suis-je ? »). | `pwd` |
| **Navigation** | `cd <dossier>` | *Change Directory* — Permet d'entrer dans un dossier ou de se déplacer dans l'arborescence. | `cd /home/tryhackme` |
| **Fichiers** | `ls` | Liste les fichiers et dossiers visibles dans le répertoire actuel (les dossiers apparaissent en **bleu**). | `ls` |
| **Lecture** | `cat <fichier>` | Affiche directement le contenu d'un fichier texte dans le terminal. | `cat access.log` |

* **Astuce terminal :** Les flèches **Haut (`↑`)** et **Bas (`↓`)** permettent de rappeler les commandes déjà tapées.

---

## 2. Recherche de fichiers et de texte

Plutôt que de chercher à la main dans des centaines de lignes ou de dossiers :

| Catégorie | Commande | Ce qu'elle fait / Explication | Exemple utilisé |
| :--- | :--- | :--- | :--- |
| **Recherche fichier** | `find -name <fichier>` | Cherche un fichier par son nom dans le dossier actuel et tous ses sous-dossiers. | `find -name passwords.txt` |
| **Recherche texte** | `grep "<texte>" <fichier>` | Cherche un mot ou une chaîne précise à l'intérieur d'un fichier et affiche les lignes correspondantes. | `grep "THM" access.log` |

---

## 3. Opérateurs et Redirections

Les opérateurs permettent de contrôler l'exécution des commandes ou d'envoyer leur résultat (*output*) dans un fichier :

| Opérateur | Rôle | Explication | Exemple utilisé |
| :--- | :--- | :--- | :--- |
| `&` | **Arrière-plan** | Lance la commande en arrière-plan sans bloquer le terminal (utile pour les tâches longues). | `commande &` |
| `&&` | **Enchaînement** | Exécute deux commandes à la suite : la seconde démarre uniquement si la première a réussi. | `cmd1 && cmd2` |
| `>` | **Redirection (écrasement)** | Envoie la sortie d'une commande dans un fichier en **écrasant** tout son contenu existant. | `echo "TryHackMe" > thm` |
| `>>` | **Redirection (ajout)** | Ajoute la sortie d'une commande **à la fin** d'un fichier existant sans rien effacer. | `echo "thm" >> thm` |

---

## 4. Pratique réalisée & Réflexes à retenir

### Ce qui a été exécuté dans le labo :
```bash
# 1. Créer un fichier 'thm' avec "TryHackMe"
echo "TryHackMe" > thm

# 2. Ajouter "thm" à la ligne suivante sans effacer le contenu précédent
echo "thm" >> thm

# 3. Vérifier le résultat dans le terminal
cat thm

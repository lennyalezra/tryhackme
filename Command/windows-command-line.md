#  Windows Command Line (`cmd.exe`)

* **Parcours :** Cyber Security 101 — Command Line (`Windows Command Line`)
* **Niveau :** Débutant solide / Initié (bases *Pre Security*, *Windows Fundamentals* et *Active Directory Basics* déjà posées)
* **Objectif :** Savoir naviguer dans l'arborescence Windows, inspecter la configuration réseau et le système, diagnostiquer les connexions, gérer les fichiers/processus et contrôler l'alimentation en ligne de commande.

---

## 1. Navigation, dossiers et arborescence

| Commande / Syntaxe | Ce qu'elle fait | Exemple / Détail |
| :--- | :--- | :--- |
| `cd` | Affiche le lecteur et le répertoire courant (« Où suis-je ? »). | `cd` → `C:\Users\strategos` |
| `cd <dossier>` | Se déplace dans le dossier cible. | `cd Users` / `cd \Treasure\Hunt` |
| `cd ..` | Remonte d'un niveau dans l'arborescence. | `cd ..` |
| `cd \` | Revient directement à la racine du lecteur `C:`. | `cd \` |
| `dir` | Liste les fichiers et dossiers visibles du répertoire courant. | `dir` |
| `dir /a` | Liste aussi les fichiers et dossiers cachés ou système. | `dir /a` |
| `dir /s` | Affiche les fichiers du dossier courant et de tous ses sous-dossiers. | `dir /s Hunt` |
| `tree` | Affiche visuellement l'arborescence des dossiers et sous-dossiers. | `tree` |
| `mkdir <dossier>` | Crée un nouveau dossier (*make directory*). | `mkdir backup_files` |
| `rmdir <dossier>` | Supprime un dossier (*remove directory*). | `rmdir backup_files` |

---

## 2. Lecture, création, copie, déplacement et suppression de fichiers

| Commande / Syntaxe | Ce qu'elle fait | Exemple / Détail |
| :--- | :--- | :--- |
| `type <fichier>` | Affiche tout le contenu d'un fichier texte d'un coup. | `type Hunt` |
| `more <fichier>` | Affiche un fichier texte page par page (`Espace` = page suivante, `Entrée` = ligne suivante). | `more long_file.txt` |
| `<cmd> \| more` | Envoie une sortie longue vers `more` pour la lire page par page. | `some_command \| more` |
| `echo texte > fichier` | Crée un fichier texte (ou écrase l'existant) avec le texte indiqué. | `echo Hello > hello.txt` |
| `copy <src> <dst>` | Copie un ou plusieurs fichiers vers une autre destination. | `copy test.txt test2.txt` |
| `copy *.md C:\Markdown` | Utilise le joker `*` pour copier tous les fichiers d'une extension. | `copy *.md C:\Markdown` |
| `move <src> <dst>` | Déplace un fichier d'un emplacement vers un autre. | `move test2.txt ..` |
| `del <fichier>` / `erase <fichier>` | Supprime un fichier. | `erase test2.txt` |

* **Astuce pratique :** Si une commande semble bloquée ou tourne trop longtemps dans `cmd.exe`, faire **`Ctrl + C`** l'interrompt.

---

## 3. Informations système et alimentation

| Commande / Syntaxe | Ce qu'elle fait | Exemple / Détail |
| :--- | :--- | :--- |
| `ver` | Affiche la version de Windows. | `ver` |
| `systeminfo` | Affiche des informations système détaillées. | `systeminfo` |
| `<commande> /?` | Affiche la page d'aide et les options d'une commande. | `netstat /?` |
| `shutdown /s` | Éteint le système. | `shutdown /s` |
| `shutdown /r` | Redémarre le système. | `shutdown /r` |
| `shutdown /a` | Annule un arrêt ou un redémarrage planifié. | `shutdown /a` |

---

## 4. Configuration réseau, diagnostic et connexions

### A. Configuration et résolution de noms
* **`ipconfig`** : affiche la configuration réseau de base (**IPv4 Address**, **Subnet Mask**, **Default Gateway**, adresse IPv6 locale).
* **`ipconfig /all`** : affiche les détails complets de la carte réseau (**Physical Address / MAC**, **DHCP Enabled**, **DHCP Server**, dates de bail *Lease Obtained / Expires*, **DNS Servers**, NetBIOS).
* **`nslookup <domaine>`** : interroge le serveur DNS par défaut pour résoudre un nom de domaine en adresse(s) IP (IPv6 / IPv4).
* **`nslookup <domaine> <serveur_DNS>`** : interroge un serveur DNS précis (ex. : `nslookup example.com 1.1.1.1`).

### B. Tests de connectivité et routage
* **`ping <cible>`** : envoie des paquets **ICMP** (*Echo Request* / *Echo Reply*) pour vérifier si la cible répond, mesurer la perte de paquets et le temps aller-retour (*round trip time* en `ms`).
* **`tracert <cible>`** : trace le chemin pris par les paquets à travers les routeurs (*hops*, jusqu'à 30 sauts max) en s'appuyant sur l'expiration du **TTL** (*Time-To-Live*).

### C. Connexions actives et ports (`netstat`)
* **`netstat`** : affiche les connexions actives, notamment celles en état **`ESTABLISHED`** (ex. : connexion **SSH** sur le port `22`).
* **`netstat -abon`** : combine quatre options clés :
  * **`-a`** : affiche toutes les connexions actives et tous les ports en écoute (**`LISTENING`**).
  * **`-b`** : affiche l'exécutable associé à chaque connexion ou port en écoute (ex. : `sshd.exe`, `svchost.exe`).
  * **`-o`** : affiche l'**ID de processus (PID)** lié à chaque entrée.
  * **`-n`** : affiche les adresses IP et numéros de ports sous forme numérique.
* **Repères vus en pratique :**
  * Port **`135`** : souvent lié à **`RpcSs`** (RPC).
  * Port **`3389`** : Bureau à distance / RDP (**`TermService`**).

---

## 5. Gestion des processus (`tasklist` et `taskkill`)

| Commande / Syntaxe | Ce qu'elle fait | Exemple / Détail |
| :--- | :--- | :--- |
| `tasklist` | Liste les processus en cours (nom de l'image, PID, session, mémoire). | `tasklist` |
| `tasklist /?` | Affiche l'aide et les filtres disponibles pour `tasklist`. | `tasklist /?` |
| `tasklist /FI "<filtre>"` | Filtre les processus selon un critère (ex. : `imagename eq ...`). | `tasklist /FI "imagename eq notepad.exe"` |
| `taskkill /PID <pid>` | Termine le processus correspondant au PID indiqué. | `taskkill /PID 1516` |
```eof

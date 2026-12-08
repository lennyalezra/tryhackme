# Windows Fundamentals 2 — TryHackMe Writeup & Notes

Notes techniques et synthèses des utilitaires d'administration Windows étudiés dans la room **Windows Fundamentals 2** sur TryHackMe.

---

##  Outils d'administration & Commandes rapides

| Outil | Exécutable / Commande | Rôle principal |
| :--- | :--- | :--- |
| **System Configuration** | `msconfig.exe` (`msconfig`) | Diagnostic de démarrage, gestion des services tiers et lanceur centralisé d'outils système. |
| **User Account Control (UAC)** | `UserAccountControlSettings.exe` | Configuration des 4 niveaux d'alerte lors des modifications système (défaut : *Notify for apps*). |
| **Computer Management** | `compmgmt.msc` | Console regroupant *System Tools*, *Storage* et *Services and Applications*. |
| **System Information** | `msinfo32.exe` (`msinfo32`) | Vue complète du matériel, des composants système et de l'environnement logiciel. |
| **Resource Monitor** | `resmon.exe` (`resmon`) | Surveillance détaillée et en temps réel par processus : CPU, RAM, Disque et Réseau. |
| **Command Prompt** | `cmd.exe` (`cmd`) | Interface en ligne de commande pour l'administration et le diagnostic réseau. |
| **Registry Editor** | `regedit.exe` (`regedit`) | Édition de la base de données hiérarchique contenant la configuration du système et des utilisateurs. |

---

##  Détails des utilitaires clés

### 1. System Configuration (`msconfig`)
* **Onglet General :** Choix du mode de démarrage (*Normal*, *Diagnostic*, *Selective*).
* **Onglet Services :** Permet d'isoler les services tiers en cochant **Hide all Microsoft services** (utile pour repérer des services non-Microsoft comme `BgInfo` de *Systems Internals*).
* **Onglet Tools :** Lanceur rapide affichant le chemin complet de chaque utilitaire système dans le champ *Selected command*.

### 2. Computer Management (`compmgmt.msc`)
* **Task Scheduler :** Automatise l'exécution de scripts ou programmes selon un déclencheur (*Trigger*, ex. `At system startup`, `At log on`, ou planification horaire).
* **Event Viewer :** Journal d'audit divisé en 3 panneaux (arborescence des journaux à gauche, résumé des événements au centre, actions à droite) et 5 niveaux de gravité.
* **Shared Folders :** Liste les partages actifs (**Shares**), les sessions connectées (**Sessions**) et les fichiers ouverts (**Open Files**). Les partages administratifs ou cachés se terminent toujours par **`$`** (`C$`, `ADMIN$`, `IPC$`).
* **Local Users and Groups (`lusrmgr.msc`) :** Gestion des utilisateurs et groupes locaux.
* **Performance Monitor (`perfmon`) & Device Manager :** Analyse des performances et gestion des périphériques matériels.
* **Disk Management :** Gestion des disques et partitions (créer, étendre, réduire un volume, attribuer une lettre de lecteur).
* **Services & WMI Control :** Gestion du type de démarrage des services (*Automatic*, *Manual*, *Disabled*) et de *Windows Management Instrumentation* (remplaçant `WMIC`, déprécié depuis Windows 10 21H1, par PowerShell).

### 3. System Information (`msinfo32.exe`)
* Divisé en trois rubriques principales sous *System Summary* : **Hardware Resources**, **Components** et **Software Environment**.
* **Environment Variables** (*Software Environment > Environment Variables*) : Stocke les variables système utilisées par l'OS et les programmes, telles que `WINDIR` ou `ComSpec` (`%SystemRoot%\system32\cmd.exe`).
* Intègre une barre de recherche en bas de fenêtre pour filtrer des valeurs précises (ex. recherche d'adresse IP dans *Components*).

### 4. Command Prompt (`cmd.exe`) — Commandes essentielles

| Commande | Description |
| :--- | :--- |
| `hostname` | Affiche le nom d'hôte de la machine. |
| `whoami` | Affiche l'utilisateur actuellement connecté (`Domaine\Utilisateur`). |
| `ipconfig` | Affiche la configuration IP de base des interfaces réseau. |
| `ipconfig /all` | Affiche la configuration réseau complète (adresse MAC, DNS, DHCP, bail). |
| `<commande> /?` | Affiche l'aide et les paramètres disponibles pour une commande (ex. `ipconfig /?`). |
| `cls` | Nettoie l'écran de l'invite de commandes. |
| `netstat` | Affiche les connexions TCP/IP actives et statistiques réseau (`-a`, `-b`, `-e`, `-n`, `-o`). |
| `net` / `net help <cmd>` | Gère les ressources réseau, utilisateurs et partages (`user`, `localgroup`, `use`, `share`, `session`). Utilise `net help` au lieu de `/?`. |

### 5. Registry Editor (`regedit.exe`)
* Base de données hiérarchique centrale stockant les profils utilisateurs, les applications installées, les associations de fichiers, la configuration matérielle et les ports utilisés.
* **Bonne pratique :** Toujours exporter une sauvegarde de la clé avant toute modification manuelle.

---

*Module complété sur [TryHackMe — Windows Fundamentals 2](https://tryhackme.com/room/windowsfundamentals2x0x).*

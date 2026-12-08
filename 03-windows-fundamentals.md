# Module 3 : Windows Fundamentals 2

Notes essentielles sur les utilitaires d'administration, de diagnostic système et de configuration avancée sous Windows (accessibles via **System Configuration** ou directement via **Exécuter** `Win + R`).

---

## 1. Vue d'ensemble des utilitaires clés

| Outil | Commande rapide (`Win + R`) | Rôle principal |
| :--- | :--- | :--- |
| **System Configuration** | `msconfig` | Gère le démarrage de Windows, les services au démarrage et lance les outils système. |
| **Change UAC Settings** | `UserAccountControlSettings.exe` | Ajuste le niveau de notification du contrôle de compte d'utilisateur (**UAC**). |
| **Computer Management** | `compmgmt.msc` | Console centralisée regroupant les outils système, le stockage et les services. |
| **System Information** | `msinfo32.exe` | Affiche l'inventaire complet du matériel, des composants et de l'environnement logiciel. |
| **Resource Monitor** | `resmon.exe` | Analyse détaillée et en temps réel des performances (**CPU**, **Mémoire**, **Disque**, **Réseau**). |
| **Command Prompt** | `cmd.exe` | Interpréteur de commandes Windows pour l'administration et le diagnostic réseau/système. |
| **Registry Editor** | `regedit.exe` | Éditeur de la base de registre hiérarchique contenant la configuration du système. |

---

## 2. System Configuration (`msconfig`)

Permet de diagnostiquer les problèmes de démarrage et de lancer rapidement les outils d'administration (onglet **Tools** → sélectionner un outil → bouton **Launch**) :
* **General :** Choisir le mode de démarrage (**Normal**, **Diagnostic** ou **Selective startup**).
* **Boot :** Options avancées de démarrage (mode sans échec / *Safe boot*, délai d'attente, OS par défaut).
* **Services :** Activer ou désactiver les services tiers ou Microsoft au démarrage (option *Hide all Microsoft services* utile pour isoler les services tiers).
* **Startup :** Redirige vers l'onglet **Startup** du Gestionnaire des tâches (*Task Manager*).
* **Tools :** Liste des utilitaires intégrés avec leur chemin exécutable exact (*Selected command*).

---

## 3. Computer Management (`compmgmt.msc`)

Console divisée en **3 grandes catégories** :

### A. System Tools (Outils système)
* **Task Scheduler :** Planifie l'exécution automatique de tâches, scripts ou programmes (à une heure précise, au démarrage, ou à l'ouverture de session d'un utilisateur).
* **Event Viewer :** Journal d'audit Windows organisé en **3 panneaux** (arborescence à gauche, résumé au centre, actions à droite) et **5 niveaux de gravité** (*Information*, *Warning*, *Error*, *Critical*, *Verbose*).
* **Shared Folders :** Gère les partages réseau :
  * **Shares :** Dossiers partagés (les partages administratifs cachés se terminent par **`$`** : `C$`, `ADMIN$`, `IPC$`).
  * **Sessions :** Utilisateurs actuellement connectés à distance.
  * **Open Files :** Fichiers ouverts à travers le réseau.
* **Local Users and Groups (`lusrmgr.msc`) :** Gestion des comptes et groupes locaux.
* **Performance (`perfmon`) :** Surveillance des performances matérielles via compteurs et journaux.
* **Device Manager :** Gestion, mise à jour ou désactivation des périphériques matériels.

### B. Storage (Stockage)
* **Disk Management :** Gestion des disques durs et partitions (créer/supprimer un volume, étendre ou réduire une partition, attribuer ou modifier une lettre de lecteur).

### C. Services and Applications
* **Services :** Gère les applications fonctionnant en arrière-plan et leur type de démarrage (**Startup type**) :
  * **Automatic :** Démarre automatiquement à chaque démarrage de Windows.
  * **Manual :** Démarre uniquement lorsqu'un utilisateur ou un autre processus le déclenche.
  * **Disabled :** Désactivé (ne peut pas démarrer).
* **WMI Control :** Configure **Windows Management Instrumentation (WMI)** permettant l'administration locale et à distance via PowerShell *(l'ancien outil CLI `WMIC` est déprécié depuis Windows 10 21H1)*.

---

## 4. System Information (`msinfo32.exe`)

Affiche une vue complète pour le diagnostic matériel et logiciel, structurée en **3 sections** :
* **System Summary :** Résumé général (version de l'OS, nom d'hôte **System Name**, processeur, mémoire RAM).
* **Hardware Resources / Components :** Détails techniques sur les composants matériels (affichage, réseau, périphériques d'entrée).
* **Software Environment :** Pilotes système, tâches actives, connexions réseau et **Environment Variables** (ex. `WINDIR`, ou `ComSpec` pointant vers `C:\Windows\system32\cmd.exe`).
* *Astuce :* Utiliser la **barre de recherche** tout en bas de la fenêtre pour filtrer une valeur précise (ex. rechercher `IP address` dans **Components**).

---

## 5. Registry Editor (`regedit.exe`)

* **Rôle :** Base de données hiérarchique centrale stockant les paramètres de configuration de Windows, des profils utilisateurs, des applications installées, des associations de fichiers, du matériel et des ports utilisés.
* **Précaution :** Toute modification incorrecte du Registre peut rendre le système instable ou empêcher son démarrage — toujours exporter une sauvegarde de la clé avant modification.

#  Module 3 : Windows Fundamentals 1

Notes essentielles sur l'architecture Windows, le système de fichiers, la gestion des comptes locaux, l'UAC et les outils d'administration.

---

## 1. Système de fichiers et Dossiers critiques

| Élément | Rôle / Caractéristiques |
| :--- | :--- |
| **NTFS** | Système de fichiers par défaut de Windows. Prend en charge la **journalisation**, le chiffrement (**EFS**), la compression et les permissions (**ACL**). |
| **FAT32 / exFAT** | Systèmes destinés aux supports amovibles (clés USB), sans gestion avancée des permissions ni journalisation. |
| `C:\Windows` (`%windir%`) | Répertoire principal contenant les fichiers vitaux du système d'exploitation. |
| `C:\Windows\System32` | Dossier critique abritant les bibliothèques (`.dll`) et exécutables système — toute altération rend Windows instable. |
| `C:\Users\<User>` | Profil utilisateur créé à la **première connexion** (*User Profile Service*), contenant `Desktop`, `Documents`, `Downloads`, `Music`, `Pictures`. |

---

## 2. Comptes utilisateurs et Groupes (`lusrmgr.msc`)

* **Accessibilité :** `Win + R` → `lusrmgr.msc` (*Local Users and Groups*).
* **Principe des groupes :** Un utilisateur hérite automatiquement des permissions de tous les groupes auxquels il appartient (onglet **Member Of**).

| Type / Compte | Groupe associé | Droits et comportement |
| :--- | :--- | :--- |
| **Administrator** | `Administrators` | Contrôle total : installation de logiciels, modification des paramètres système, gestion des comptes et groupes. |
| **Standard User** | `Users` | Limité à ses propres fichiers et à l'utilisation des logiciels installés ; aucune modification système autorisée. |
| **Guest** *(Built-in)* | `Guests` | Compte intégré pour l'accès invité ponctuel (*Built-in account for guest access to the computer/domain*), désactivé par défaut. |

---

## 3. Sécurité : User Account Control (UAC)

* **Objectif :** Réduire l'impact des malwares en évitant qu'un administrateur exécute ses tâches quotidiennes avec des privilèges élevés.
* **Fonctionnement :**
  * À l'ouverture de session d'un **Administrator**, le jeton d'accès fonctionne **sans privilèges élevés** par défaut.
  * Toute action système déclenche une **invite UAC** (*UAC prompt*) demandant confirmation (ne s'applique pas par défaut au compte *built-in Administrator*).
  * Pour un **Standard User**, les exécutables exigeant une élévation affichent une **icône de bouclier** et demandent le mot de passe d'un administrateur.

---

## 4. Interfaces de configuration et Supervision

| Outil | Accès rapide | Utilité principale |
| :--- | :--- | :--- |
| **Settings** | Menu Démarrer → *Settings* | Interface moderne (depuis Windows 8) pour les réglages courants. |
| **Control Panel** | Menu Démarrer → *Control Panel* | Interface historique pour les paramètres avancés (cartes réseau, logiciels via *Programs and Features*, *Windows Defender Firewall*). |
| **Task Manager** | **`Ctrl + Shift + Esc`** | Affiche les applications, les processus en arrière-plan et l'utilisation **CPU / RAM / Disque / Réseau** (via **More details**). |

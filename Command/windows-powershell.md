#  Module : Windows PowerShell (Niveau débutant / initié)

Fiche de synthèse orientée pratique et cybersécurité (**Red Team / Blue Team / Admin**) pour **Windows PowerShell** (`PS C:\...>`), dans la continuité de `cmd.exe` et des fondamentaux système/réseau.

> **Règle d'or :** Fiche pédagogique (syntaxes, rôles, cas d'usage) — aucun flag ni donnée sensible d'instance n'est copié tel quel.

---

## 1. PowerShell vs `cmd.exe` (ce qu'il faut retenir)

* **`cmd.exe` (`C:\Users\...>`):** invite de commandes classique de Windows, orientée texte[cite: 7].
* **PowerShell (`PS C:\Users\...>`):** shell et langage d'automatisation utilisant des **cmdlets** au format `Verbe-Nom` (ex. : `Get-LocalUser`, `Get-Process`) et manipulant des objets.
* **Lancer PowerShell depuis `cmd.exe` :** taper `powershell` puis **Entrée** (l'invite passe sur `PS ...>`).
* **Piège classique :** remplacer les espaces réservés comme `<Utilisateur>` par le vrai nom **sans** chevrons `<` ou `>` (sinon `Illegal characters in path`).

---

## 2. Informations système et réseau

| Cmdlet | Rôle | Comparaison / usage |
| :--- | :--- | :--- |
| `Get-ComputerInfo` | Vue d'ensemble complète de la configuration système (OS, build, matériel, BIOS). | Plus complet que la commande classique `systeminfo`. |
| `Get-NetIPConfiguration` | Détails des interfaces réseau (IPv4/IPv6, passerelle par défaut, DNS). | Proche de `ipconfig`. |
| `Get-NetIPAddress` | Détails de toutes les adresses IP configurées (y compris celles non actives). | Utile pour l'inventaire réseau fin. |

---

## 3. Utilisateurs locaux et système de fichiers

* **`Get-LocalUser` :** liste les comptes utilisateurs locaux, leur état (`Enabled` : `True`/`False`) et leur `Description`.
* **`Get-ChildItem -Path <chemin> -Recurse -Force` :** parcourt récursivement un dossier et ses sous-dossiers, y compris les éléments cachés/système (`-Force`).
* **`Get-Content -Path <fichier>` :** lit et affiche le contenu d'un fichier texte.

---

## 4. Analyse temps réel, intégrité et flux NTFS

| Cmdlet / Commande | Rôle en cybersécurité (Blue / Red / Admin) |
| :--- | :--- |
| `Get-Process` | Liste les processus actifs (CPU, mémoire, PID `Id`, nom) pour repérer des comportements anormaux. |
| `Get-Service` | Liste les services (`Running`, `Stopped`, `Paused`), leur `Name` et leur `DisplayName` (utile pour détecter une altération). |
| `Get-NetTCPConnection` | Affiche les connexions TCP et la propriété **`OwningProcess`** (PID du processus à l'origine de la connexion). |
| `Get-FileHash -Path <fichier>` | Calcule le hash (par défaut `SHA256`) pour vérifier l'intégrité d'un fichier ou détecter une modification. |
| `Get-Item -Path <fichier> -Stream *` | Inspecte les flux de données NTFS, dont les **Alternate Data Streams (ADS)** au-delà du flux normal `:$DATA`. |

---

## 5. Scripting et exécution à distance

* **Scripting (`.ps1`) :** regroupe des commandes pour automatiser des tâches répétitives, limiter les erreurs et gagner du temps :
  * **Blue Team :** analyse de logs, détection d'anomalies, extraction d'IOCs, réponse automatisée.
  * **Red Team :** énumération, exécution distante, tests de résilience.
  * **Admin système :** conformité, intégrité, gestion de configuration.
* **`Invoke-Command` :** exécute des commandes ou scripts sur un hôte distant :
  ```powershell
  Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }

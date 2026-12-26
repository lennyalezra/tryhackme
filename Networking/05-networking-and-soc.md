#  Windows PowerShell (Administration, Analyse & Scripting)

* **Niveau :** Débutant / Initié (bases *cmd.exe*, système et réseau en cours d'acquisition)
* **Règle d'or :** Fiche pédagogique (notions, syntaxes et cas d'usage) — aucun *flag* ni donnée d'instance sensible n'est publié.

---

## 1. Connexion & lancement de PowerShell

* **Depuis `cmd.exe` (`C:\Users\...>`):** taper `powershell` puis **Entrée** (l'invite passe sur `PS ...>`).
* **Via SSH (depuis l'AttackBox) :** connexion SSH vers l'IP cible (`MACHINE_IP`) avec les identifiants du labo.
* **Piège fréquent :** remplacer les espaces réservés comme `<Utilisateur>` par le vrai nom **sans** chevrons `<` ou `>`.

---

## 2. Découverte, aide & équivalences (`Verbe-Nom`)

* **Convention `Verbe-Nom` :** les cmdlets suivent la forme `Verbe-Nom` et manipulent des objets structurés plutôt que du texte brut.
* **`Get-Command` :** liste les cmdlets, fonctions, alias et scripts disponibles (ex. `Get-Command -CommandType "Function"`).
* **`Get-Help <cmdlet>` :** affiche l'aide et les exemples (ex. `Get-Help Get-Date -examples`).
* **`Get-Alias` :** affiche les alias pratiques pour retrouver ses repères depuis `cmd.exe` (ex. `dir` → `Get-ChildItem`, `cd` → `Set-Location`, `cat` → `Get-Content`).
* **`Find-Module` / `Install-Module` :** recherche et installe des modules depuis un dépôt comme *PSGallery* (nécessite un accès Internet).

---

## 3. Système, réseau, utilisateurs & fichiers

| Cmdlet / Commande | Rôle principal |
| :--- | :--- |
| `Get-ComputerInfo` | Informations système complètes (OS, build, matériel, BIOS), plus détaillé que `systeminfo`. |
| `Get-NetIPConfiguration` | Détails réseau des interfaces (IPv4/IPv6, passerelle, DNS), proche de `ipconfig`. |
| `Get-NetIPAddress` | Détails de toutes les adresses IP configurées (y compris inactives). |
| `Get-LocalUser` | Liste les comptes utilisateurs locaux, leur état (`Enabled`) et leur `Description`. |
| `Get-ChildItem -Path <chemin> -Recurse -Force` | Parcourt un dossier et ses sous-dossiers, y compris les éléments cachés/système (`-Force`). |
| `Get-Content -Path <fichier>` | Affiche le contenu d'un fichier texte. |

---

## 4. Analyse temps réel, intégrité & flux NTFS

* **`Get-Process` :** affiche les processus actifs (CPU, mémoire, PID `Id`, nom).
* **`Get-Service` :** affiche l'état des services (`Running`, `Stopped`, `Paused`), `Name` et `DisplayName`.
* **`Get-NetTCPConnection` :** affiche les connexions TCP actives et `OwningProcess` (PID du processus associé).
* **`Get-FileHash -Path <fichier>` :** calcule l'empreinte d'un fichier (par défaut `SHA256`) pour vérifier son intégrité.
* **`Get-Item -Path <fichier> -Stream *` :** affiche les flux NTFS d'un fichier, dont les **Alternate Data Streams (ADS)** au-delà du flux par défaut `:$DATA`.

---

## 5. Scripting & exécution à distance

* **Scripting (`.ps1`) :** regroupe des commandes pour automatiser des tâches répétitives en administration, **Blue Team** (logs, anomalies, IOCs, détection) ou **Red Team** (énumération, exécution distante, tests de résilience).
* **`Invoke-Command` :** exécute des commandes ou un script sur une machine distante :
  ```powershell
  Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }

# 04 - Active Directory Basics

## 1. Architecture et composants clés
* **Active Directory (AD) :** Service d'annuaire Microsoft permettant de centraliser la gestion des identités, des machines et des stratégies de sécurité sur un réseau Windows.
* **Domain Controller (DC) :** Serveur critique hébergeant l'annuaire AD, assurant l'authentification des utilisateurs et stockant les empreintes (*hashes*) des mots de passe du domaine (`thm.local`).
* **Organizational Units (OU) :** Conteneurs hiérarchiques permettant d'organiser les objets (utilisateurs, groupes, ordinateurs) par service ou fonction afin de déléguer des droits et d'appliquer des stratégies ciblées.

---

## 2. Gestion des utilisateurs, groupes et délégation (`dsa.msc`)
* **Types de groupes :**
  * **Security Groups :** Attribuent des permissions sur des ressources (dossiers partagés, imprimantes, droits AD).
  * **Distribution Groups :** Utilisés uniquement pour les listes de diffusion de messagerie.
* **Délégation de contrôle (*Delegate Control*) :** Accorde à un compte non-administrateur des droits précis sur une OU donnée sans lui donner les droits d'administrateur du domaine.

### Ce que j'ai réalisé dans le lab :
1. **Organisation des utilisateurs :** Création de l'OU `Sales` et répartition des comptes métiers (`THM\phillip`, `THM\sophie`, `THM\Mark`).
2. **Délégation et réinitialisation de mot de passe :** Délégation des droits de réinitialisation de mot de passe à `THM\phillip` sur l'OU `Sales`, puis changement du mot de passe de `THM\sophie` via PowerShell :
   ```powershell
   # Réinitialiser le mot de passe d'un utilisateur avec un compte délégué
   Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Credential (Get-Credential) -Verbose

   # Forcer le changement de mot de passe à la prochaine connexion
   Set-ADUser -ChangePasswordAtLogon $true -Identity sophie

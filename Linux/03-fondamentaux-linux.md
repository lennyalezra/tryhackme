#  Les Fondamentaux de Linux (Linux Fundamentals - Part 3)

| Détail | Information |
| :--- | :--- |
| **Plateforme** | TryHackMe (Pre-Security / Cyber Security 101) |
| **Module** | Les Fondamentaux de Linux (Partie 3) |
| **Niveau** | Débutant  |
| **Date** | 4 décembre 2026 |
| **Objectif** | Administrer un système Linux : transfert de fichiers, gestion des processus et services, automatisation (`cron`), paquets (`apt`) et analyse des journaux (`/var/log`). |

---

##  Pourquoi ces compétences sont clés en Cybersécurité ?

En environnement réel (serveurs d'entreprise, machines compromises ou infrastructures cloud), un analyste sécurité ou un pentester doit savoir ce qui tourne sur la machine, comment les données entrent et sortent, et où retrouver les traces d'une activité suspecte :

* **Transfert de fichiers (`wget`, `scp`, `python3 -m http.server`) :** Indispensable pour récupérer des outils d'audit ou exfiltrer/déplacer des fichiers entre deux machines sans interface graphique.
* **Surveillance des processus et services (`ps`, `systemctl`) :** Permet de repérer un programme malveillant caché en arrière-plan ou de contrôler les services critiques (Apache, SSH).
* **Automatisation et persistance (`cron`) :** Les tâches planifiées servent autant aux sauvegardes légitimes des administrateurs qu'aux mécanismes de persistance utilisés par des attaquants.
* **Investigation numérique (`/var/log`) :** Les journaux système constituent la boîte noire du serveur pour reconstituer une attaque (brute force, requêtes web malveillantes, élévation de privilèges).

---

## 1. Transfert de Fichiers entre Machines

### Héberger un serveur web temporaire avec Python
* **Explication :** Permet de partager instantanément les fichiers du répertoire courant sur le réseau via HTTP (par défaut sur le port `8000`).
* **Commande utilisée :**
```bash
tryhackme@linux3:~$ python3 -m http.server
Serving HTTP on 0.0.0.0 port 8000 ([http://0.0.0.0:8000/](http://0.0.0.0:8000/)) ...

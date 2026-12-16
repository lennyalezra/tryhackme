#  Module Réseau : Protocoles Fondamentaux (DNS, WHOIS, HTTP, FTP, SMTP, POP3, IMAP)

Fiche de notes issue de **TryHackMe** (*Networking Core Protocols*), rédigée avec un niveau clair et pratique (fonctionnement sous les interfaces graphiques, commandes CLI et pièges rencontrés en TP).

---

## 1. DNS (*Domain Name System*)

* **Rôle :** Traduit un nom de domaine lisible (ex. `example.com`) en adresse IP afin de ne pas avoir à mémoriser des adresses IP (hors adresses privées locales).
* **Couche & ports :** Couche **Application (Layer 7)** du modèle OSI ; utilise **UDP port 53** par défaut et **TCP port 53** en repli (*fallback*).

### Enregistrements DNS principaux
* **`A` :** Associe un nom d'hôte à une ou plusieurs adresses **IPv4** (ex. `93.184.215.14`).
* **`AAAA` :** Associe un nom d'hôte à une ou plusieurs adresses **IPv6** (ex. `2606:2800:21f:cb07:6820:80da:af6b:8b2c`).
* **`CNAME` (*Canonical Name*) :** Fait pointer un nom de domaine vers un **autre nom de domaine**.
* **`MX` (*Mail Exchange*) :** Indique le serveur de messagerie chargé de recevoir les e-mails du domaine.

### Commandes utiles
```bash
nslookup [www.example.com](https://www.example.com)
tshark -r dns-query.pcapng -Nn

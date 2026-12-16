#  Module Réseau : Protocoles Fondamentaux (DNS, WHOIS, HTTP, FTP, SMTP, POP3, IMAP)

Notes d'apprentissage issues de **TryHackMe** sur le fonctionnement des principaux protocoles réseau « sous le capot » (couche Application / modèle OSI) et leur manipulation en ligne de commande (`nslookup`, `whois`, `telnet`, `ftp`).

---

## 1. DNS (*Domain Name System*)

* **Rôle :** Résout un nom de domaine lisible (ex. `example.com`) en adresse IP afin de ne pas avoir à mémoriser d'adresses IP (sauf IP privées locales).
* **Couche & ports :** Couche **Application (Layer 7)** du modèle OSI ; utilise **UDP port 53** par défaut et **TCP port 53** en repli (*fallback*).

### Enregistrements DNS essentiels
* **`A` :** Associe un nom d'hôte à une ou plusieurs adresses **IPv4** (ex. `93.184.215.14`).
* **`AAAA` :** Équivalent de l'enregistrement `A` pour l'adresse **IPv6** (ex. `2606:2800:21f:cb07:6820:80da:af6b:8b2c`).
* **`CNAME` (*Canonical Name*) :** Associe un nom de domaine à un **autre nom de domaine**.
* **`MX` (*Mail Exchange*) :** Spécifie le serveur de messagerie chargé de gérer les e-mails pour un domaine.

### Commandes utiles
```bash
nslookup [www.example.com](https://www.example.com)
tshark -r dns-query.pcapng -Nn

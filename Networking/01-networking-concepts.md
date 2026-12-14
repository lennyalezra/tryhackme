#  Réseaux, Protocoles & SOC / SIEM (TryHackMe)

Notes pratiques sur l'analyse d'alerte SOC/SIEM (*Advent of Cyber — Day 13*) et les fondements réseaux (*Networking Concepts*).

---

## 1. SOC & SIEM — Triage d'alerte et *Hand-off*

* **Rôle d'un SIEM :** Centralise les journaux (*logs*), corrèle les événements, applique des règles de détection et génère des alertes pour l'équipe SOC.
* **Cycle d'investigation :** `Event` (événement brut) $\rightarrow$ `Alert` (signal suspect) $\rightarrow$ `Incident` (activité malveillante confirmée).
* **Bonnes pratiques de *hand-off* (passage de relais) :**
  * S'appuyer uniquement sur les **faits prouvés** dans la chronologie (*timeline*).
  * Écarter les activités légitimes normales (ex. : vérification de mise à jour vers une destination approuvée).
  * Épingler les anomalies pertinentes (ex. : connexions répétées vers une destination non approuvée suivies d'une perte de *heartbeat*).
  * **Ne jamais accuser un acteur ni conclure à la cause globale** tant que ce n'est pas confirmé : documenter l'actif, l'observation factuelle et l'action suivante (ex. : *Escalate for investigation*).

---

## 2. Le modèle OSI (7 couches)

Moyen mnémotechnique (de la couche 1 à la couche 7) : **« Please Do Not Throw Spinach Pizza Away »**.

| Couche | Nom | Rôle principal | Exemples / Unités |
| :--- | :--- | :--- | :--- |
| **Layer 7** | Application | Services réseau pour les applications utilisateurs | HTTP, FTP, DNS, SMTP, IMAP |
| **Layer 6** | Presentation | Encodage, compression, chiffrement | ASCII, Unicode, MIME, JPEG, PNG |
| **Layer 5** | Session | Établissement, maintien et synchronisation des sessions | NFS, RPC |
| **Layer 4** | Transport | Communication de bout en bout, segmentation, fiabilité | **TCP** (*segment*), **UDP** (*datagram*) |
| **Layer 3** | Network | Adressage logique et routage entre réseaux | **IP**, **ICMP**, VPN (*packet*) |
| **Layer 2** | Data Link | Transfert sur un même segment local (adresses MAC) | Ethernet (`802.3`), WiFi (`802.11`) (*frame*) |
| **Layer 1** | Physical | Support physique et transmission des bits (`0` / `1`) | Câbles Ethernet, fibre optique, WiFi (2.4 / 5 / 6 GHz) |

---

## 3. IPv4, sous-réseaux et routage

* **Format IPv4 :** 4 octets (32 bits), chaque octet compris entre `0` et `255` (ex. : `192.168.1.10`).
* **Adresses particulières & masque :**
  * Avec le masque `255.255.255.0` (`/24`), les 24 premiers bits identifient le sous-réseau et le dernier octet identifie l'hôte.
  * La première adresse (`.0`) est l'adresse **réseau** ; la dernière (`.255`) est l'adresse de **broadcast** (cible tous les hôtes du sous-réseau).
* **Plages privées (RFC 1918) :**
  * `10.0.0.0` – `10.255.255.255` (`/8`)
  * `172.16.0.0` – `172.31.255.255` (`/12`)
  * `192.168.0.0` – `192.168.255.255` (`/16`)
  * Les adresses privées nécessitent un routeur avec **NAT** pour accéder à Internet.
* **Commandes réseau :** `ipconfig` (Windows) ; `ifconfig` ou `ip a s` / `ip address show` (Linux).

---

## 4. UDP, TCP et encapsulation

* **UDP :** Sans connexion (*connectionless*), plus rapide, sans garantie de livraison ni accusé de réception $\rightarrow$ produit un **datagram**.
* **TCP :** Orienté connexion (*connection-oriented*), fiable et ordonné grâce au **three-way handshake** (`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`) et aux numéros de séquence/acquittement $\rightarrow$ produit un **segment**.
* **Ports :** Identifient les processus sur une machine (de `1` à `65535`, le port `0` étant réservé).
* **Encapsulation (de haut en bas) :**
  `Application data` $\rightarrow$ `Segment (TCP) / Datagram (UDP)` $\rightarrow$ `Packet (IP)` $\rightarrow$ `Frame (Ethernet / WiFi)`.

---

## 5. Connexion TCP manuelle avec `telnet` et HTTP/1.1

`telnet` ouvre une connexion TCP brute vers un port donné (par défaut le port `23` si le port est omis) :

```bash
telnet <MACHINE_IP> 80

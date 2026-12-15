# TryHackMe : Networking Essentials

## 1. DHCP (*Dynamic Host Configuration Protocol*)
- **Rôle :** attribue automatiquement une configuration réseau minimale à un appareil qui rejoint un réseau :
  - **IP address** + **subnet mask**
  - **Router** (ou **default gateway**) pour sortir du réseau local
  - **DNS server** pour résoudre les noms de domaine
- **Intérêt vs configuration manuelle (*static IP*) :** évite de configurer manuellement chaque appareil (surtout les mobiles) et prévient les **IP address conflicts** (deux hôtes avec la même IP). Les **servers** gardent plutôt une IP statique pour rester accessibles à une adresse fixe.
- **Transport et ports :** protocole *application-level* basé sur **UDP** — le **server** écoute sur **UDP port 67**, et le **client** envoie depuis **UDP port 68**.
- **Les 4 étapes (DORA) :**
  1. **DHCP Discover** : le client n'a pas encore d'IP ; il envoie un *broadcast* (`0.0.0.0` → `255.255.255.255`, MAC `ff:ff:ff:ff:ff:ff`) pour localiser un DHCP server.
  2. **DHCP Offer** : le DHCP server propose une IP disponible et la configuration associée.
  3. **DHCP Request** : le client diffuse (`0.0.0.0` → `255.255.255.255`) qu'il accepte l'IP proposée (même *Transaction ID*, ex. `0xfb92d53f`).
  4. **DHCP ACK (*Acknowledge*)** : le DHCP server confirme le bail (*lease*) de l'adresse ; le client est opérationnel.
- **Exemple de capture (`tshark`) :**
  ```text
  tshark -r DHCP-G5000.pcap -n

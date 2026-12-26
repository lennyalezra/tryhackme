# Fiche — Analyse réseau avec `tcpdump`

- **Niveau** : Débutant / Intermédiaire (CLI Linux, lecture PCAP, filtres BPF)
- **Source d'étude** : Salle TryHackMe *Tcpdump* (fichiers de capture locaux, sans flag).

## 1. Vérification de l'environnement & de la capture
- Vérifier la taille du fichier (`ls -lh traffic.pcap`) : un fichier de 24 octets indique souvent une capture vide/tronquée ; en cas de souci persistant, relancer la machine du labo.
- Éviter les `Broken pipe` sur les gros fichiers (139M) en redirigeant vers un fichier temporaire avant d'inspecter.
- Astuce validation : désactiver la traduction automatique du navigateur sur les plateformes d'exercices pour éviter les erreurs de formatage.

## 2. Options d'affichage essentielles
| Option | Rôle | Exemple |
| :--- | :--- | :--- |
| `-r <fichier>` | Lit un fichier PCAP | `tcpdump -r traffic.pcap` |
| `-n` | Désactive la résolution DNS/noms | `tcpdump -r traffic.pcap -n` |
| `-e` | Affiche l'en-tête liaison (adresses MAC) | `tcpdump -r traffic.pcap -n -e arp` |
| `-q` | Sortie courte / résumée | `tcpdump -r traffic.pcap -q` |
| `-A` | Charge utile en ASCII | `tcpdump -r traffic.pcap -A` |
| `-xx` | Données en hexadécimal | `tcpdump -r traffic.pcap -xx` |
| `-X` | Hexadécimal + ASCII | `tcpdump -r traffic.pcap -X` |

## 3. Filtres utiles (BPF & tailles)
- **ARP ciblé + MAC émettrice (Request vs Reply)** :
  ```bash
  tcpdump -r traffic.pcap -n -e arp | grep -i "192.168.124.137"

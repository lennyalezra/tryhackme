# Module 6.2 — Public Key Cryptography Basics

Notes de révision TryHackMe sur la cryptographie asymétrique, l'échange de clés, SSH, les certificats et GPG.

## Exigences de sécurité
* **Authentication** : vérifier l'identité de l'interlocuteur.
* **Authenticity** : vérifier l'origine d'un message ou d'un fichier.
* **Integrity** : garantir qu'il n'y a pas eu d'altération.
* **Confidentiality** : empêcher l'accès aux personnes non autorisées.

## Chiffrement hybride (échange de clés)
Le chiffrement asymétrique est plus lent que le symétrique : on l'utilise donc surtout pour négocier/transmettre un secret de session (clé + algorithme symétriques), puis le chiffrement symétrique prend le relais pour le débit.

## RSA
Sécurité basée sur la difficulté de factoriser un grand produit $n = p \times q$.
* **Clé publique** : $(n, e)$
* **Clé privée** : $(n, d)$ avec $e \cdot d \equiv 1 \pmod{\phi(n)}$
* **Indicatrice d'Euler** : $\phi(n) = (p - 1)(q - 1)$ (ex. : $p = 4391, q = 6659 \Rightarrow \phi(n) = 29228620$)
* **Outils CTF cités** : `RsaCtfTool`, `rsatool`

## Diffie-Hellman
Établit un secret partagé sur un canal non sécurisé sans transmettre la clé en clair :
* Clés publiques : $A = g^a \bmod p$ et $B = g^b \bmod p$
* Secret partagé : $B^a \bmod p = A^b \bmod p = g^{ab} \bmod p$
* Souvent couplé à RSA (signatures/authentification) pour limiter les attaques *Man-in-the-Middle*.

## SSH
* Génération de clés : `ssh-keygen -t ed25519` (ou RSA, ECDSA, DSA)
* Déploiement de la clé publique : `ssh-copy-id` / `~/.ssh/authorized_keys`
* Permissions de la clé privée : `600` (ou plus restrictif)
* Connexion avec clé : `ssh -i <cle_privee> user@host`

## Signatures numériques et certificats TLS
* **Signature numérique** : hachage du document puis chiffrement du *hash* avec la clé privée ; vérification avec la clé publique.
* **Certificats TLS** : chaîne de confiance remontant à une CA racine ; **Let's Encrypt** permet d'obtenir des certificats gratuits.

## PGP / GPG
* **GPG** : implémentation open-source du standard OpenPGP.
* Commandes utiles :
  ```bash
  gpg --import <cle.key>
  gpg --decrypt <message.gpg>

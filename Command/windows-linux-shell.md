# TryHackMe — Linux Shell & Bash Scripting

## 1. Shells Linux
* **Bash** : shell par défaut sur la plupart des distributions Linux.
* **Zsh** et **Fish** : shells alternatifs offrant des fonctionnalités supplémentaires (complétion, personnalisation, ergonomie).

## 2. Commandes essentielles
* `pwd` : affiche le répertoire courant.
* `cd <dossier>` : change de dossier.
* `ls` : liste les fichiers et dossiers du répertoire courant.
* `cat <fichier>` : affiche le contenu d'un fichier.
* `grep <motif> <fichier>` : recherche un motif ou un mot-clé dans un fichier.
* `history` : affiche l'historique des commandes exécutées.
* `nano <fichier>` : ouvre ou édite un fichier dans l'éditeur `nano`.
* `chmod +x <script>.sh` : rend un script exécutable.
* `./<script>.sh` : exécute le script depuis le répertoire courant.

## 3. Bases du scripting Bash
* **Shebang (`#!/bin/bash`)** : indique l'interpréteur Bash en première ligne du script.
* **Commentaires (`# ...`)** : notes ignorées lors de l'exécution.
* **Variables** : stockage de valeurs (ex. `directory="/var/log"`, `flag="thm-flag01-script"`) et accès via `$nom_variable`.
* **Boucles (`for ... in ...; do ...; done`)** : itération sur une liste de fichiers ou de valeurs.
* **Conditions (`if [ ... ]; then ...; fi`)** : exécution conditionnelle selon un test.

## 4. Atelier pratique — `flag_hunt.sh`
* **Objectif** : parcourir les fichiers `.log` d'un répertoire pour repérer un mot-clé.
* **Configuration** : renseigner `directory="/var/log"` et `flag="thm-flag01-script"`, rendre `flag_hunt.sh` exécutable avec `chmod +x`, puis l'exécuter avec `./flag_hunt.sh`.
* **Résultats relevés dans le labo** :
  * Fichier contenant le mot-clé : `authentication.log`[cite: 5, 6]
  * Réponse à la question *Where is the cat sleeping?* : `under the table`[cite: 7]

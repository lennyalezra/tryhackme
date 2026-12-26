# Fiche — Triage d'incident & Note de passation (Hand-off)

- **Niveau** : Débutant / Intermédiaire (bases SOC, distinction observation vs conclusion)
- **Contexte** : Analyse d'alerte et rédaction d'une note de passation entre analystes (sans divulgation de flag ni d'informations sensibles).

## 1. Principe clé : Observation vs Conclusion
- **Observation** : ce que les logs/preuves montrent factuellement (ex. connexions répétées suivies d'une perte de *heartbeat*).
- **Conclusion** : attribution (qui / pourquoi) ou lien de causalité global non prouvé. En l'absence de preuve solide, on **ne devine pas** afin d'éviter de faire perdre du temps au SOC suivant.

## 2. Différence Piste (Lead) vs Incident confirmé
- **Lead** : signal corrélé exploitable (ex. destination non approuvée contactée 3 fois avant arrêt du *heartbeat*), mais origine, vecteur et impact complet encore inconnus.
- **Incident confirmé** : chaîne d'événements et impacts démontrés par les preuves.

## 3. Structure d'une note de passation (Hand-off)
1. **Actif concerné** : identifiant précis de la machine/système.
2. **Observation utile** : fait mesurable et horodaté.
3. **Action suivante** : escalade ou pivot d'investigation (réseau, logs système, etc.).

## 4. Bonnes pratiques GitHub / Documentation
- Séparer les dossiers par domaine (`Command/`, `Linux/`, `Windows/`, `Networking/`).
- Garder une numérotation cohérente et mettre à jour le `README.md`.

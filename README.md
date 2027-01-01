# Veille Aruba / HPE Networking

Système de veille automatisé des vulnérabilités sur les équipements **Aruba / HPE Networking**,
de la collecte brute jusqu'à la communication client en français, en architecture 100 % serverless AWS.

## Le besoin

Les bulletins de vulnérabilités (CVE) sont publiés en anglais, dans un format technique,
sur la base américaine NVD. Ce projet délivre au client une communication claire, en français,
actionnable, sans intervention humaine.

## L'architecture
NVD (API publique)
│  toutes les heures (fenêtre glissante 15 jours)
▼
Lambda « veille-aruba » : collecte, anti-doublons (DynamoDB),
│                        filtre produit Aruba (analyse des CPE)
▼
DynamoDB « alertes-aruba »
│  toutes les heures, par lots de 5
▼
Lambda « generateur-communications » : rédaction en français via IA générative
│
▼
API Gateway + Lambda « api-alertes »
│
▼
Portail web (S3) : compteurs, recherche, filtres, impression, export CSV

## Décisions techniques défendables

- **Filtre produit à 3 paliers** : rejet uniquement des CVE prouvées hors périmètre
  (analyse des CPE), conservation des CVE non catégorisées par la NVD (fréquent sur les
  CVE récentes), traçage des rejets dans les logs. Résultat : 29 faux positifs identifiés
  sur 140 alertes, zéro perte par excès de filtrage.
- **Traitement par lots de 5** : absorbe les limites d'appels de l'API d'IA générative.
- **Anti-doublons** : la base sert de mémoire ; chaque exécution n'insère que du nouveau.
- **CORS maîtrisé** sur l'API pour permettre au portail d'appeler les données.

## Contenu du dépôt

- `lambdas/veille_aruba.py` — collecte NVD + filtre Aruba
- `lambdas/generateur_communications.py` — rédaction IA des communications
- `lambdas/api_alertes.py` — exposition des alertes
- `site/index.html` — portail web (HTML/CSS/JS, sans framework)

## Stack

AWS Lambda · DynamoDB · API Gateway · S3 · EventBridge · Python · IA générative

---
*Projet personnel de veille cybersécurite — démonstration en direct sur demande.*

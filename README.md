# JLV STRUCTURAL ENGINE V2.0

**Professional Scientific Edition — JLV LABS**

[Ouvrir l’application](https://jlv-73.github.io/jlv-structural-engine/)

Laboratoire interactif de résistance des matériaux (RDM) et de visualisation 3D de poutres. Application HTML autonome, sans serveur applicatif ni clé API.

## Fonctionnalités

- Poutres bi-appuyées et en porte-à-faux ; modèle d’Euler–Bernoulli.
- Charges ponctuelle et uniformément répartie, poids propre optionnel.
- Réactions, efforts internes, contraintes, rotations et flèches ; visualisation 3D interactive.
- Études paramétriques, comparaison A/B et exports PNG, CSV, SVG, JSON et impression PDF.
- Utilisable hors connexion après téléchargement du fichier `index.html`.

## Prise en main

Ouvrir le site ou télécharger `index.html` puis l’ouvrir dans un navigateur moderne compatible WebGL. Choisir un cas de référence, modifier les paramètres et explorer les diagrammes.

## Limites scientifiques — important

Outil pédagogique et d’exploration scientifique, non certifié. Élasticité linéaire et petites déformations ; béton assimilé à un matériau homogène non fissuré. Pas de dimensionnement réglementaire, de vérification de capacité portante ou de ferraillage. Ne pas utiliser comme seule base d’une décision de sécurité ou de dimensionnement réel. Toute application à un ouvrage réel exige une validation par un professionnel qualifié.

## Version et provenance

Version 2.0 : fichier HTML original fourni par JLV LABS, publié sans modification sous le nom `index.html`. Le rapport de livraison communiqué par l’auteur annonce 443 contrôles réussis ; les scripts et rapports de cette campagne ne font pas partie de cette publication initiale.

SHA-256 du HTML : `af8f6dd18a955758bc56e757769dbb0b78aad7529fabad137d8056d3ad79cfa5`.

Conception JLV LABS. Three.js r180 et OrbitControls : licence MIT reproduite dans le HTML. Aucune licence générale de réutilisation de l’application n’est ajoutée à ce dépôt.

# CAPTAIN-LocalLLM

Pose des questions à un petit modèle d’IA qui s’exécute sur l’appareil du visiteur, à partir de ses propres documents. Un outil gratuit de [Captain Soluce](https://www.captainsoluce.fr).

Sur le site : https://www.captainsoluce.fr/captain-localllm

## Fichiers

- `outil.html` : l’outil complet (style, structure et script).
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d’Odoo.

## Mise à jour

Cet outil garde ses modèles dans le navigateur et lit les pages du site : il s’exécute donc dans la page elle-même, pas dans un cadre isolé. Par sécurité, le bloc Odoo charge `outil.html` à une version précise du dépôt, dont il vérifie l’empreinte. Après une modification, il faut reporter la nouvelle version et la nouvelle empreinte dans le bloc Odoo (`integration-odoo.html`).

## Données

Les questions et les documents restent sur l’appareil. Les bibliothèques (WebLLM, Transformers.js, PDF.js, Mammoth) et les modèles sont chargés depuis des services extérieurs ; ils gardent leurs propres licences. Le code étant chargé depuis GitHub, GitHub reçoit l’adresse IP des visiteurs.

## Droits

Code publié pour consultation. Aucune licence de réutilisation n’est accordée à ce jour.

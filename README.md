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

Auteur : Vincent Pleux. © 2026 Vincent Pleux et CAPTAIN SOLUCE. Code sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager à des fins non commerciales, en conservant la mention « Required Notice » du fichier `LICENSE`. L'usage commercial demande un accord : voir [USAGE-COMMERCIAL.md](USAGE-COMMERCIAL.md).

Cet outil s'appuie sur le travail de ces auteurs, dont les composants gardent leurs licences :

- bibliothèques : WebLLM de MLC AI, Transformers.js de Hugging Face, PDF.js de Mozilla, Mammoth de Michael Williamson ;
- modèles : SmolLM2 de Hugging Face, Qwen 2.5 d'Alibaba Cloud, Llama 3.2 de Meta (Built with Llama), Gemma 4 de Google, multilingual-e5-small de Liang Wang et ses coauteurs, Whisper d'OpenAI.

Liens et licences : [LICENCES-TIERS.md](LICENCES-TIERS.md). Qwen 2.5 3B est réservé à un usage non commercial.

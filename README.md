# spoto-legal

Pages légales publiques de SPOTO (CGU, politique de confidentialité, suppression de compte), servies sous [spoto.live](https://spoto.live) via GitHub Pages.

Ce repo est **généré**, pas édité à la main. Source de vérité : `docs/legal/*.md` dans le repo privé de l'application, construit par `scripts/build-legal-site.py` (marked + un petit template HTML).

Pour republier après une mise à jour du contenu source : régénérer via le script, puis remplacer le contenu de ce repo (branche `main`) par le dossier `legal-site/` généré.

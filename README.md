# Portfolio professionnel — Data Analysis

Site statique en HTML/CSS/JavaScript, prêt à être publié avec GitHub Pages.

## Personnalisation obligatoire avant publication

Dans `index.html`, remplacer :
- `VOTRE_EMAIL` par l'adresse e-mail professionnelle (dans le lien mailto et le texte visible) ;
- `+221XXXXXXXXX` et `+221 XX XXX XX XX` par le numéro de téléphone ;
- le lien LinkedIn générique par le profil LinkedIn réel.
- éventuellement `DA.` par les initiales souhaitées.

## Projets présentés

1. **Budget_Dr BA.pbix** : le descriptif reprend les champs et visuels détectés dans le rapport (revenus, dépenses, épargne, catégories, institutions et mois). Les valeurs numériques ne sont pas affichées car elles n'ont pas été extraites de manière fiable du fichier PBIX.
2. **AUDIT_NOTES.pbix** : suivi des notes de frais, montants, justificatifs, services, catégories, employés et approbateurs. Les indicateurs sont décrits sans inventer de résultats chiffrés.
3. **TEST BSID 3(1).xlsx** : analyse des ventes du 1er trimestre 2026. Le tableau principal contient 18 ventes et le chiffre d'affaires total indiqué dans le classeur est de 12 140 000 FCFA. Parts régionales : Dakar 43,84 %, Thiès 34,23 %, Saint-Louis 21,93 %.

Les aperçus graphiques des deux rapports Power BI sont des illustrations stylisées, pas des captures d'écran ni des données reconstruites du PBIX.

## Publication GitHub Pages

1. Créer un dépôt GitHub public, par exemple `portfolio-data`.
2. Décompresser le dossier et téléverser `index.html`, `style.css`, `script.js`, `README.md` et le dossier `data` à la racine du dépôt.
3. Dans GitHub : **Settings → Pages**.
4. Choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
5. Après publication, l'adresse sera de la forme `https://VOTRE-PSEUDO.github.io/portfolio-data/`.
6. Le QR code sera généré à partir de cette adresse définitive.

Le site utilise Google Fonts et Chart.js via CDN (connexion Internet nécessaire pour ces ressources, même si le site lui-même est statique).

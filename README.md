# Triathlon Congo

Jeu 3D de triathlon (nage, moto, course à pied) dans la savane de RD Congo.
Jouable dans le navigateur, **installable** sur téléphone et **jouable hors ligne**.

## Publier sur GitHub Pages (gratuit)

1. Sur github.com, créez un dépôt (ex. `triathlon-congo`), en **Public**.
2. Cliquez **Add file → Upload files**, puis glissez **tout le contenu** de ce dossier
   (`index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll`, dossiers `icons` et `vendor`).
   Validez avec **Commit changes**.
3. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez
   **Deploy from a branch**, branche **main**, dossier **/(root)**, puis **Save**.
4. Après 1 à 2 minutes, le jeu est en ligne à l'adresse
   `https://VOTRE-NOM.github.io/triathlon-congo/`.

## Utiliser hors ligne

- Ouvrez l'adresse **une première fois avec internet** : le jeu se met en cache automatiquement.
- Ensuite il se lance sans réseau. Sur Android (Chrome) : menu ⋮ → **Installer l'application**
  pour avoir l'icône Vin Ngisa sur l'écran d'accueil.
- Le service worker exige `https` : GitHub Pages le fournit. Ouvrir `index.html` directement
  depuis les fichiers du téléphone fonctionne aussi, mais sans installation ni cache.

## Mettre à jour le jeu

Remplacez `index.html` dans le dépôt, puis dans `sw.js` changez
`const VERSION = 'triathlon-congo-v1'` en `v2`, `v3`… pour que les joueurs reçoivent la nouvelle version.

## Contenu

- `index.html` : le jeu (personnages et obstacles GLB intégrés)
- `vendor/three.min.js` : three.js r128 (local, plus besoin d'internet)
- `sw.js`, `manifest.webmanifest` : mode hors ligne et installation
- `icons/` : logo Vin Ngisa (icône, favicon, version vectorielle `logo.svg`)

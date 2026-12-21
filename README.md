# Emu

Émulateur Game Boy Advance pour iPhone, dans le navigateur.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'application : bibliothèque, manette, sauvegardes, vitesse, retour arrière, codes de triche |
| `core/mgba_libretro.js` + `core/mgba_libretro.wasm` | Moteur d'émulation mGBA (EmulatorJS, paquet `@emulatorjs/core-mgba` 4.2.3) |
| `core/mgba-license.txt` | Licence du moteur (MPL 2.0) |
| `core/emu-demo.json` | Petite démo pour vérifier que tout marche |
| `netlify.toml` | Réglages de mise en ligne |

## Mise en ligne

Le dépôt est relié à Netlify : chaque modification envoyée sur la branche `main`
est mise en ligne automatiquement en une minute environ. Il n'y a plus de dossier
à glisser à la main.

Sur l'iPhone, fermer puis rouvrir Emu depuis l'icône pour charger la nouvelle version.

Emu ne contient aucun jeu commercial.

# Love & Colabs

Jeu de drague au bureau et de révision du cours de sourcing, avec un open space à explorer.

Tout le code est dans `index.html`. Les images et les sons sont dans les dossiers à côté. Il n'y a rien à installer.

## Mettre le jeu en ligne avec GitHub Pages

1. Sur GitHub, crée un dépôt public (New repository).
2. Add file → Upload files : glisse tout le contenu de ce dossier, puis Commit changes.
   `index.html` doit rester à la racine du dépôt.
3. Settings → Pages → Branch : `main`, dossier `/ (root)`, puis Save.
4. L'adresse du jeu s'affiche sur cette même page une fois la mise en ligne finie.

## Modifier le jeu

Dans `index.html`, cherche :

- `const TIPS` : les conseils des trois collègues, manche par manche
- `const ROUNDS` : les questions des QCM
- `const FLIRTS` et `const REPLIES` : les dialogues avec Mickaël
- `const NPC` : la place de chaque personnage sur la carte
- `const ITEMS` : les meubles

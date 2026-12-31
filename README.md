# Marque-points

Compteur de scores pour jeux de cartes : Cinq rois, Scopa, Skyjo, Barbu, Skull King et compteur libre.

## Mettre en ligne avec GitHub Pages

1. Créer un dépôt, par exemple `marque-points`.
2. Ajouter tous les fichiers à la racine (**Add file > Upload files**), puis **Commit changes**.
3. Ouvrir **Settings > Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après quelques minutes, l'adresse est `https://VOTRE-PSEUDO.github.io/marque-points/`.

## Installer sur le téléphone

Ouvrir l'adresse, puis « Ajouter à l'écran d'accueil » depuis le menu du navigateur (iPhone : bouton Partager dans Safari).

## Bon à savoir

- La partie en cours est enregistrée sur l'appareil, sans historique.
- L'application ne garantit pas le fonctionnement hors connexion.

## Règles de calcul

- **Cinq rois** : 11 manches, le joueur qui termine marque 0, le plus petit total gagne.
- **Scopa** : cartes, sept, sept de carreau, carreau (1 point chacun) et scopas, victoire à 21.
- **Skyjo** : score doublé si le joueur qui termine n'a pas strictement le plus petit (score positif).
- **Barbu** : pli 5, cœur 10, dame 20, barbu 50, dernier pli 100, puis tutti frutti. Le plus petit total gagne.
- **Skull King** : 10 manches. Annonce réussie : 20 par pli ; ratée : -10 par pli d’écart. Annonce de 0 : plus ou moins 10 × la manche. Bonus seulement si l’annonce est réussie. Le plus grand total gagne. Extensions : butin, pari de Rascal (10 ou 20, gagné ou perdu selon l’annonce) ; Kraken et baleine blanche ne donnent aucun point.

## Modifier

Tout est dans `index.html`. Les joueurs de base sont dans `BASE`, leurs couleurs dans `FIXED`, les points du Barbu dans `BC`.

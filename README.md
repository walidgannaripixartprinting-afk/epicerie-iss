# Épicerie — Gestion de stock (prototype v0.2)

## Lancer l'application
Ouvrir `index.html` dans un navigateur moderne. Aucun serveur ni installation n'est nécessaire.

## Fonctionnalités actuelles
- Tableau de bord et alertes de stock
- Catalogue : ajout, modification, suppression, recherche et filtre
- Mouvements : entrées, sorties et ajustements
- Ventes : enregistrement et déduction automatique du stock
- Données persistées localement dans `localStorage`

## Important
- Les produits initiaux sont des exemples de démonstration, pas un catalogue tunisien vérifié.
- Les données restent dans le navigateur utilisé. Elles ne sont pas encore synchronisées entre appareils.
- Aucune connexion Google Sheets n'est configurée à ce stade.
- Les données locales peuvent être effacées en supprimant les données du site dans le navigateur.

## Publication GitHub Pages
1. Créer un dépôt GitHub.
2. Téléverser `index.html`, `styles.css`, `app.js` et ce README à la racine.
3. Dans Settings → Pages, choisir `Deploy from a branch`, puis `main` et `/ (root)`.
4. Enregistrer et attendre la publication.

La connexion Google Sheets + Apps Script sera ajoutée après validation du fonctionnement et des champs métier.

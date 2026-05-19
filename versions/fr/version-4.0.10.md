
# Notes de mise à jour

## Version 4.0.10 - Mai 2025

### Résumé
Cette mise à jour apporte des corrections fonctionnelles et quelques ajouts/améliorations.

### Nouvelles fonctionnalités
- **Clic droit pour les actions**: Ajout de la possibilité de cliquer droit sur une ligne dans le tableau pour afficher les actions (La sélection de texte est gérée)
- **Affichage de version**: Le numéro de version est maintenant affiché et un point rouge est affiché si une mise à jour est disponible
- **Historique des transactions**: Ajout d'un filtre dans la colonne "Type de badge" pour filtrer suivant les types de transactions (Badge opérateur de mobilité, prépayé, carte bancaire, etc...)

### Bugs corrigés
- Stations: La recherche des bornes ne fonctionnait pas sur les bornes hors ligne
- L'accès aux pages incidents et transactions pouvait émettre une erreur
- Certaines pages pouvaient émettre plusieurs mêmes requêtes
- Modal de la borne: Certains boutons étaient manquants et certains boutons étaient cliquables alors que les conditions n'étaient pas respectées
- Modal (Liste des badges présentés): La date n'était pas affichée
- Modal (Liste des badges présentés): Traduction manquante pour le titre permettant de décire les status
- Historique des transactions: L'export ne prenait pas en compte le nouveau filtre "Type de badge"
- Amélioration de la performance du chargement des cartes
- La modification de transaction ne fonctionnait pas correctement
- Certains prix de portefeuille ne sont pas affichés avec le bon format (xx.xx €)
- Création/Modification d'un déplacement: Certains marqueurs n'étaient pas cliquables
- Ajout de traductions manquantes sur certaines pages

### Améliorations
- Affichage du min et max du portefeuille sur mobile et dans le tableau
- Vérification du duplicat de données sur la page de création de borne
- Amélioration de l'export des transactions
# Éprouver et publier

## Éprouver

1. Recompiler (ou réexécuter) et retester chaque exemple de la skill depuis une copie propre.
2. Relecture par un second modèle (`gemini-orchestrator`, mode audit, s'il est installé). Le contenu part chez ce fournisseur : le dire avant.

## Publier

Dans un dépôt Git séparé du dossier d'entraînement.

1. Relire chaque fichier qui partira : données personnelles, secrets, chemins locaux, contenu d'un tiers.
2. Licence : la faire choisir à l'utilisateur.
3. README : à quoi sert la skill, un aperçu visuel (captures ou schéma), les étapes, installation pour Windows, macOS et Linux, exemple d'appel, contenu du dépôt, limites connues, licence. Chaque affirmation doit être vraie aujourd'hui.
4. Demander : nom du dépôt, public ou privé. Un dépôt public peut être copié même après suppression.
5. Commit avec l'adresse « noreply » de l'hébergeur, puis push. Relire après coup l'adresse, la visibilité et l'identifiant du commit distant.
6. La skill installée et le dépôt sont deux copies : reporter toute correction dans les deux.

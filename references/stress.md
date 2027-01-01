# Épreuve de charge

But : savoir à partir de quel volume le code casse, pour l'écrire dans la skill. Choisir les axes qui ont un sens pour le langage et ce que l'utilisateur construit.

| Axe | Exemples |
|---|---|
| Volume | éléments, lignes, octets en entrée |
| Profondeur | imbrication des données, récursion |
| Répétition | boucles, mises à jour, connexions |
| Simultanéité | tâches, requêtes, écritures concurrentes |
| Cohabitation | dépendances chargées seules puis ensemble, versions en double |

## Méthode

1. Plafonner avant de lancer : un processus par palier, mémoire et durée limitées. Dire à l'utilisateur que la machine peut ralentir.
2. Monter par paliers croissants, s'arrêter au premier échec. Une dichotomie commence par des échecs, qui peuvent laisser le moteur inutilisable et fausser la suite.
3. À chaque palier, vérifier que le travail a eu lieu (compter les résultats). Un chiffre sans résultat est faux.
4. Mesurer en mode optimisé et en mode développement quand les deux existent, dans l'environnement réel et pas seulement simulé.
5. Mesurer aussi l'opération inverse (supprimer, fermer, annuler) : elle peut coûter bien plus que la création.
6. Après un échec, refaire le même palier sans la bibliothèque, pour attribuer la limite au code, à la bibliothèque ou à la plateforme.
7. Une épreuve interrompue par le temps compte comme un résultat : « non terminé en N s ».

## Noter

Dans le journal : seuil confortable, seuil gênant, casse, machine, versions, date. Un seul poste donne des ordres de grandeur. Chaque casse est un piège au format de `pieges.md`.

Les dépendances à charger ensemble s'installent dans un dossier à part, avec l'accord de l'utilisateur.

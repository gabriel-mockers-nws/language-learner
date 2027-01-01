# Entraînement

Un exercice = un petit projet séparé, avec ses tests écrits avant le comportement. Réussi quand format, lint (avertissements traités en erreurs) et les preuves du type du langage passent.

| Niveau | Thème | Exemple | Ce qu'il fait sortir |
|---|---|---|---|
| 1 | Bases et texte | fréquence des mots | types, chaînes, Unicode |
| 2 | Structures | cache LRU | mémoire, propriété, complexité |
| 3 | Erreurs | analyse d'une durée « 1h30m » | cas limites, messages, dépassements |
| 4 | Abstraction | formes et traitements communs | le système de types |
| 5 | Concurrence | groupe de travailleurs | courses, interblocages, arrêt propre |
| 6 | Entrées-sorties | petit serveur ou client | délais, fermetures, entrées hostiles |
| 7 | Synthèse | évaluateur d'expressions | tout à la fois |

Un niveau sans objet dans le langage (concurrence en SQL) se remplace par son équivalent ou se déclare sauté.

## Évaluer chaque exercice

- Voir échouer chaque nouveau test : casser une ligne, le lancer, restaurer. Un test resté vert est à renforcer.
- Lancer le programme dans son environnement réel : les tests ne montrent ni l'empaquetage, ni la configuration, ni la mise en page.
- Relire son propre code contre le guide de référence.
- Logique qui analyse, calcule ou met en cache : comparer à une version naïve sur des entrées aléatoires.
- Affirmation de performance : mesurer avant et après, en mode optimisé. Sans écart, douter d'abord de la mesure : vérifier que le travail a lieu.

## Temps restant

Varier un exercice réussi : entrées géantes, annulation, autre paradigme, bibliothèque courante (avec accord). Recommencer sans relire la première solution.

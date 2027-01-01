# Entraînement

Un exercice = un petit projet séparé, avec ses tests écrits avant le comportement. Réussi quand format, lint (avertissements traités en erreurs) et tests passent.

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

- Relire son propre code contre le guide de référence.
- Logique qui analyse, calcule ou met en cache : comparer à une version naïve sur des entrées aléatoires.
- Affirmation de performance : mesurer avant et après, en mode optimisé.

## Temps restant

Varier un exercice réussi : entrées géantes, annulation, autre paradigme, bibliothèque courante (avec accord). Recommencer sans relire la première solution.

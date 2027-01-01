# Essai à froid et témoin

But : mesurer ce que la skill ajoute à ce que le modèle fait déjà seul. Deux sous-agents coûtent des jetons : demander l'accord, pour le premier puis pour le témoin.

## Préparer

- Un exercice neuf, qui n'a pas servi à l'entraînement, avec un énoncé qui ne nomme aucun piège et des interfaces assez précises pour être testées.
- Des tests de correction tirés des pièges, rangés hors de portée des sous-agents.
- Deux dossiers identiques : énoncé et fichiers fournis.

## Lancer

| | Essai | Témoin |
|---|---|---|
| Skill | la skill seule | aucune |
| Énoncé, outils, limites, modèle | identiques | identiques |

Chaque sous-agent reçoit l'interdiction de lire l'autre essai, les exercices d'entraînement et les tests. Contrôler après coup ses appels d'outils dans sa transcription.

## Corriger

- Les mêmes tests et les mêmes contrôles des deux côtés, puis l'application réellement lancée.
- Chaque test avec une limite de temps ; un test qui ne finit pas se relance seul, puis se vérifie autrement.
- Un essai qui bloque la suite de tests du projet s'en retire (test désactivé avec sa raison), et la suite se relance.

## Conclure

Rapporter un tableau : réussites, échecs, ce que chacun fait mieux, durée, jetons. Puis trancher, règle par règle :

| Constat | Dans la skill |
|---|---|
| réussi des deux côtés | le modèle le fait seul : raccourcir ou retirer |
| réussi avec la skill seulement | apport réel : garder, le mettre en avant |
| mieux chez le témoin | le reprendre |
| échec des deux côtés | piège manquant : l'ajouter |
| la skill gêne, manque ou reste floue | corriger, avec un test si c'est du code |

Déclarer les biais : un seul essai par côté, tests écrits par l'auteur de la skill, domaines non couverts par l'exercice. Une skill corrigée après l'essai est « non réessayée ».

Terminé quand : le tableau est rendu et chaque constat a sa décision.

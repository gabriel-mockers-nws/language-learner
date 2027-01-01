# Exemples tirés d'un entraînement React (2027-01-01)

Illustrations, à lire seulement pour comprendre une étape. React 19.3, une seule machine.

## Vérifier sans compilateur

- TypeScript et ESLint passaient ; les tests unitaires aussi. Seul le navigateur a montré que la page et la route API d'une application Next ne partageaient pas leurs données en mémoire.
- Un test de cache vide passait quoi qu'il arrive. Casser une ligne exprès a révélé plus tard deux autres tests trop faibles.
- Une mesure sans écart venait d'une donnée « lourde » que le compilateur avait supprimée.

## Épreuve de charge

- La recherche de profondeur par dichotomie a débordé la pile d'abord : le moteur n'affichait plus rien et les chiffres suivants étaient faux.
- `content-visibility` accélérait le montage (gardé comme bonne pratique à l'entraînement) mais rendait la suppression quadratique : 21 s à 50 000 lignes, aussi en DOM pur.
- 1 000 listes imbriquées plantaient l'onglet, en DOM pur aussi, bien avant la limite de composants mesurée (environ 9 500).

## Essai à froid et témoin

| | Avec la skill | Témoin |
|---|---|---|
| 23 tests communs | 23 | 23 |
| 20 000 réponses imbriquées | réussi | test non terminé en 280 s, onglet planté à 1 000 |
| Brouillon de formulaire | un seul | un par salle (mieux) |
| Durée, jetons | 217 s, 92 000 | 86 s, 75 000 |

- Le modèle évitait seul réponses tardives, double envoi, stockage corrompu, grandes listes et failles d'autorisation : la skill n'y ajoutait rien de mesurable.
- Apport observé : le cas extrême (fil très profond), un message de réussite, davantage de tests.
- L'essai a révélé un défaut dans un exemple de code de la skill (ancien résultat réaffiché) et un exemple manquant (pagination).
- Le témoin a appris : le seuil d'imbrication du DOM, et qu'un test qui ne finit pas bloque `npm test` pour tout le projet.

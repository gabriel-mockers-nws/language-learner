---
name: language-learner
description: "Apprendre un langage de programmation en le pratiquant, puis en tirer une skill <langage>-ultime (pièges, problèmes, bonnes pratiques) pour une autre session IA. Utiliser quand l'utilisateur veut que l'agent s'entraîne à un langage ou le maîtrise, ou qu'il crée une skill de codage pour un langage."
argument-hint: "[langage à apprendre]"
---

# Language learner

Le livrable est une skill `<langage>-ultime` qu'une session neuve, sans mémoire de celle-ci, suit pour bien coder. Sa matière vient du **journal des pièges** : ce qui a réellement échoué pendant l'entraînement.

Répondre dans la langue de l'utilisateur.

## 0. Le langage

L'appel donne le langage (`/language-learner Go`, ou nommé dans la demande) : passer à l'étape 1.

Appel sans langage : demander lequel apprendre, en une question courte et naturelle, par exemple « Quel langage voulez-vous que j'apprenne ? », puis attendre la réponse. Ne rien lancer avant, et ne pas le deviner d'après le dossier ouvert.

## 1. Cadrer

Fixer : le langage, la durée d'entraînement (sinon, la série d'exercices de `references/entrainement.md` une fois), le guide de référence (une skill de bonnes pratiques installée, sinon la documentation officielle), et ce que l'utilisateur veut construire. Ne demander que ce qui ne se déduit pas.

Terminé quand : langage, durée et guide sont écrits en tête du journal.

## 2. Outiller

Vérifier la chaîne présente : compilateur ou interpréteur, formateur, linter, tests. Toute installation ou dépendance attend l'accord de l'utilisateur, avec son nom, sa source et la raison.

Terminé quand : un programme minimal passe format, lint et test, ou chaque outil absent est noté « indisponible » avec la conséquence.

## 3. S'entraîner

Suivre `references/entrainement.md`. Chaque erreur de compilation, test rouge, alerte du linter ou surprise entre au journal au moment où elle arrive, au format de `references/pieges.md`.

Terminé quand : la durée est écoulée ou chaque niveau applicable est réussi, et chaque échec rencontré a son entrée.

## 4. Vérifier les faits

Confronter à la documentation officielle les versions, API et règles qui iront dans la skill. Noter la source et la date. Ce qui n'est pas confirmé porte la mention « non vérifié ».

Terminé quand : chaque affirmation de version ou d'API a une source datée ou sa mention.

## 5. Rédiger la skill

Suivre `references/gabarit-skill.md`. Appeler `writing-for-agents` si elle est installée.

Terminé quand : chaque entrée du journal est reprise dans la skill ou écartée avec sa raison.

## 6. Interface graphique, seulement si elle s'applique

Le langage sert à faire des interfaces **et** l'utilisateur en veut : suivre `references/interface.md`. Sinon (scripts, requêtes, services, bibliothèques, ligne de commande), passer à l'étape 7.

## 7. Éprouver

Suivre « Éprouver » dans `references/publication.md` : exemples recompilés, relecture par un second modèle, essai par une session qui n'a que la skill.

Terminé quand : chaque remarque est corrigée ou contestée avec une preuve, et chaque contrôle non fait est déclaré.

## 8. Installer et publier

Copier la skill dans le dossier des skills de l'agent (`~/.claude/skills/<langage>-ultime/`). Commit et publication seulement à la demande : suivre « Publier » dans `references/publication.md`.

Terminé quand : la skill est installée et le compte rendu dit ce qui a été fait, vérifié, et laissé ouvert.

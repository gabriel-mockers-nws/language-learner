<div align="center">

# language-learner

**Faites apprendre un langage à votre agent, et gardez ce qu'il a appris.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-5a4fcf) ![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-0055a4) ![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)

</div>

Un modèle connaît la syntaxe de la plupart des langages. Ce qui lui manque dans une nouvelle session, ce sont les erreurs déjà commises : l'API qui a changé, le cas limite oublié, le volume à partir duquel tout casse.

`language-learner` fait pratiquer le langage, note chaque échec, produit une skill `<langage>-ultime`, puis **mesure ce que cette skill apporte réellement**.

## Sommaire

- [Le parcours](#le-parcours)
- [Selon le type de langage](#selon-le-type-de-langage)
- [L'entraînement](#lentraînement)
- [L'épreuve de charge](#lépreuve-de-charge)
- [L'essai à froid et le témoin](#lessai-à-froid-et-le-témoin)
- [Ce que vous obtenez](#ce-que-vous-obtenez)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Garde-fous](#garde-fous)
- [Contenu du dépôt](#contenu-du-dépôt)
- [Limites connues](#limites-connues)
- [Licence](#licence)

## Le parcours

```mermaid
flowchart TD
    A[1. Cadrer et classer le langage] --> B[2. Outiller]
    B --> C[3. S'entraîner]
    C --> S[4. Éprouver la charge]
    C -->|chaque échec| J[(Journal des pièges)]
    S -->|chaque casse| J
    S --> D[5. Vérifier les faits]
    J --> E[6. Rédiger la skill]
    D --> E
    E --> G[7. Interface graphique]
    G --> H[8. Éprouver la skill]
    H --> I[9. Essai à froid et témoin]
    I --> K[10. Installer et publier]
```

Chaque étape a un critère de fin. Une étape sans objet pour le langage se saute, avec la raison écrite dans le journal.

## Selon le type de langage

Tout ne se compile pas. Le type décide de ce qui prouve que le code tient.

| Type | Exemples | Preuves |
|---|---|---|
| Compilé | Rust, Go, C# | compilation, lint, tests |
| Types vérifiés à part | TypeScript, Python annoté | vérificateur, lint, tests, construction |
| Sans compilation ni types | JavaScript, PHP, shell | contrôle de syntaxe, lint, tests qui exécutent chaque branche |
| Requêtes et déclaratif | SQL | exécution sur une base jetable, plan d'exécution |

Une bibliothèque ou un framework compte comme un langage. Un projet mêlé cumule les lignes.

## L'entraînement

Sept niveaux, chacun avec des tests écrits avant le code, et vus échouer.

| Niveau | Thème | Exemple |
|:-:|---|---|
| 1 | Bases et texte | fréquence des mots |
| 2 | Structures | cache LRU |
| 3 | Erreurs | analyse d'une durée |
| 4 | Abstraction | formes et traitements communs |
| 5 | Concurrence | groupe de travailleurs |
| 6 | Entrées-sorties | petit serveur ou client |
| 7 | Synthèse | évaluateur d'expressions |

Vous pouvez aussi fixer une durée : « entraîne-toi deux heures ».

Chaque échec entre au **journal des pièges** avec le symptôme, le message, la cause, la correction, la règle et l'état de la preuve : reproduit, lu dans une source datée, ou non vérifié.

## L'épreuve de charge

Volume, profondeur, répétition, simultanéité, cohabitation des dépendances : l'agent monte par paliers, dans des processus à mémoire et durée limitées, jusqu'au premier échec. Il note où le code est à l'aise, où il gêne et où il casse.

## L'essai à froid et le témoin

Le même exercice neuf est confié à deux sous-agents : l'un avec la skill seule, l'autre sans rien. Les mêmes tests, qu'ils ne voient pas, corrigent les deux.

| Constat | Décision |
|---|---|
| réussi des deux côtés | le modèle le fait seul : raccourcir la règle |
| réussi avec la skill seulement | apport réel : garder |
| mieux chez le témoin | le reprendre |
| échec des deux côtés | ajouter le piège |

Sur un premier entraînement en React, 23 tests communs ont réussi des deux côtés ; seul un cas extrême les a départagés. [Le détail](references/exemples-react.md).

## Ce que vous obtenez

```text
<langage>-ultime/
├── SKILL.md              la démarche pour coder dans ce langage
├── references/
│   ├── pieges.md
│   ├── bonnes-pratiques.md
│   ├── outils.md         versions et commandes, avec sources datées
│   └── controle.md
└── assets/               points de départ
```

**Et les interfaces ?** Si le langage sert à en construire et que vous en voulez, l'agent propose des styles (WinUI 3 / Fluent, Apple, Material, GNOME, terminal, web), monte une vitrine pour les comparer et corrige les défauts visuels.

## Installation

Il faut [Claude Code](https://claude.com/claude-code) et Git.

Windows (PowerShell) :

```powershell
git clone https://github.com/gabriel-mockers-nws/language-learner.git "$env:USERPROFILE\.claude\skills\language-learner"
```

macOS et Linux :

```sh
git clone https://github.com/gabriel-mockers-nws/language-learner.git ~/.claude/skills/language-learner
```

Déjà installée par `git clone` ? Lancez `git pull` dans ce dossier.

## Utilisation

Donnez le langage avec l'appel :

```text
/language-learner Go, une heure d'entraînement
```

Appelée seule (`/language-learner`), la skill demande d'abord quel langage apprendre.

Ou en langage courant :

> Entraîne-toi à coder en TypeScript, puis fais-en une skill.

## Garde-fous

- Aucune installation ni dépendance sans votre accord.
- Aucun sous-agent d'essai sans votre accord : ils coûtent des jetons.
- Aucune publication sans votre accord.
- Ce qui n'a pas été vérifié est écrit « non vérifié ».

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| [SKILL.md](SKILL.md) | les étapes et leurs critères de fin |
| [references/entrainement.md](references/entrainement.md) | exercices et évaluation |
| [references/pieges.md](references/pieges.md) | format du journal |
| [references/stress.md](references/stress.md) | épreuve de charge |
| [references/gabarit-skill.md](references/gabarit-skill.md) | structure de la skill produite |
| [references/interface.md](references/interface.md) | interface graphique |
| [references/publication.md](references/publication.md) | mise à l'épreuve et publication |
| [references/essai-comparatif.md](references/essai-comparatif.md) | essai à froid et témoin |
| [references/exemples-react.md](references/exemples-react.md) | cas réels qui illustrent les étapes |

## Limites connues

- La méthode vient de deux entraînements réels, en Rust ([rust-ultime](https://github.com/gabriel-mockers-nws/rust-ultime)) et en React ([react-ultime](https://github.com/gabriel-mockers-nws/react-ultime)). La version actuelle n'a **pas encore été déroulée de bout en bout**, ni essayée sur un langage de requêtes ou sans compilation comme PHP.
- L'essai comparatif repose sur un seul essai par côté, avec des tests écrits par l'auteur de la skill : il indique une tendance, pas une mesure.
- La durée et le coût en jetons dépendent fortement du langage et du temps demandé.
- `writing-for-agents`, `gemini-orchestrator` et `frontend-orchestrator` sont utilisées si vous les avez ; elles ne sont pas fournies ici.

## Licence

[MIT](LICENSE)

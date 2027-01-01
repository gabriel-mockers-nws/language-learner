<div align="center">

# language-learner

**Faites apprendre un langage à votre agent, et gardez ce qu'il a appris.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-5a4fcf) ![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-0055a4) ![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)

</div>

Un modèle connaît la syntaxe de la plupart des langages. Ce qui lui manque dans une nouvelle session, ce sont les erreurs déjà commises : l'API qui a changé, le cas limite oublié, la commande introuvable sur votre machine.

`language-learner` fait pratiquer le langage, note chaque échec, puis produit une skill `<langage>-ultime` que n'importe quelle session suivante peut suivre.

## Sommaire

- [Le parcours](#le-parcours)
- [L'entraînement](#lentraînement)
- [Le journal des pièges](#le-journal-des-pièges)
- [Ce que vous obtenez](#ce-que-vous-obtenez)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Garde-fous](#garde-fous)
- [Contenu du dépôt](#contenu-du-dépôt)
- [Limites connues](#limites-connues)

## Le parcours

```mermaid
flowchart TD
    A[1. Cadrer] --> B[2. Outiller]
    B --> C[3. S'entraîner]
    C -->|chaque échec| J[(Journal des pièges)]
    C --> D[4. Vérifier les faits]
    J --> E[5. Rédiger la skill]
    D --> E
    E --> F{Interface graphique ?}
    F -->|oui| G[6. Styles, vitrine, corrections]
    F -->|non| H[7. Éprouver]
    G --> H
    H --> I[8. Installer et publier]
```

Chaque étape a un critère de fin : l'agent ne passe pas à la suivante sur une impression.

## L'entraînement

Sept niveaux, chacun avec des tests écrits avant le code.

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

## Le journal des pièges

C'est le cœur de la skill. Chaque entrée garde le symptôme, le message exact, la cause, la correction, la règle à appliquer et **l'état de la preuve** : reproduit, lu dans une source datée, ou non vérifié.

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

**Et les interfaces ?** Si le langage sert à en construire et que vous en voulez, l'agent propose des styles (WinUI 3 / Fluent, Apple, Material, GNOME, terminal, web), compile une vitrine pour les comparer et corrige les défauts visuels. Pour un langage sans interface, cette étape est ignorée.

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

## Utilisation

Donnez le langage avec l'appel :

```text
/language-learner Go, une heure d'entraînement
```

Appelée seule (`/language-learner`), la skill vous demande d'abord quel langage apprendre, puis attend votre réponse.

Ou en langage courant :

> Entraîne-toi à coder en TypeScript, puis fais-en une skill.

## Garde-fous

- Aucune installation ni dépendance sans votre accord.
- Aucune publication sans votre accord.
- Ce qui n'a pas été vérifié est écrit « non vérifié ».

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| [SKILL.md](SKILL.md) | les huit étapes |
| [references/entrainement.md](references/entrainement.md) | exercices et évaluation |
| [references/pieges.md](references/pieges.md) | format du journal |
| [references/gabarit-skill.md](references/gabarit-skill.md) | structure de la skill produite |
| [references/interface.md](references/interface.md) | branche interface graphique |
| [references/publication.md](references/publication.md) | mise à l'épreuve et publication |

## Limites connues

- La méthode vient d'un parcours réel mené en Rust, qui a donné [rust-ultime](https://github.com/gabriel-mockers-nws/rust-ultime). Sous cette forme générale, elle n'a **pas encore été exécutée** sur un autre langage.
- La durée et le coût en jetons dépendent fortement du langage et du temps demandé.
- `writing-for-agents`, `gemini-orchestrator` et `frontend-orchestrator` sont utilisées si vous les avez ; elles ne sont pas fournies ici.

## Licence

[MIT](LICENSE)

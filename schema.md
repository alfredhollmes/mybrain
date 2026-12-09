# Schéma du dépôt alfred-brain

> Comment ce dépôt est organisé, et le vocabulaire que tous les agents partagent.

## Arborescence

```
alfred-brain/
├── README.md     page d'accueil GitHub, renvoie à agent.md
├── agent.md      accueil, identité, résumé des règles
├── schema.md     ce fichier
├── projets/      une page par projet
└── skills/       un dossier par skill, avec son SKILL.md
```

## Conventions

- Fichiers en Markdown (`.md`), noms en minuscules, sans accents ni espaces (`mon-projet.md`).
- Un sujet = un fichier. Avant d'en créer un, vérifie qu'il n'existe pas déjà.
- Chaque fichier commence par un titre `#` et une ligne `>` qui dit à quoi il sert.
- Un skill = un dossier `skills/<nom>/` contenant un `SKILL.md`, avec en tête `name` et `description`.
- Le dépôt contient des faits et des règles validés, pas des comptes rendus de session.
- Modifier `agent.md`, `schema.md` ou un skill demande l'accord de Franck. Les fichiers de `projets/` sont tenus par l'agent responsable du projet.

## Git

- Récupère la dernière version (`git pull`) avant de lire ou de modifier.
- Un commit par modification cohérente, avec un message en français qui dit ce qui change.
- Signe tes commits avec ton nom d'agent : `Agent: <hermes|claude|chatgpt>` en dernière ligne du message.
- Ne réécris jamais l'historique (pas de `push --force`).

## Vocabulaire commun

### Agents
`hermes`, `claude`, `chatgpt`

### Projets
| Projet | Fichier | Agent responsable |
|---|---|---|
| jobing | [projets/jobing.md](projets/jobing.md) | claude |
| veille | [projets/veille.md](projets/veille.md) | hermes |
| todolist | [projets/todo.md](projets/todo.md) | hermes |
| divers | (pas de fichier) | hermes, par défaut |

### Tags Gmail
Détail et règles dans [skills/boite-alfred](skills/boite-alfred/SKILL.md).

| Famille | Valeurs |
|---|---|
| `actor/` | `read-by-<agent>`, `claimed-by-<agent>` |
| `project/` | `jobing`, `veille`, `todolist`, `divers` |
| `status/` | `wip`, `close` |

Ajouter un agent, un projet ou un tag : Franck met d'abord à jour ce fichier, puis crée le tag dans Gmail.

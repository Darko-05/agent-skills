# Skills

Mes skills open source pour Claude Code, OpenCode, Antigravity CLI (agy), Kiro CLI et les autres agents qui lisent le format `SKILL.md`.

| Skill | Rôle |
|---|---|
| [cycle-dev](skills/cycle-dev/SKILL.md) | Cycle de développement T1 à T11, avec une preuve de sortie par étape |

## Installation

Depuis la racine du dépôt cloné, copier le skill dans le dossier lu par ton outil :

| Outil | Dossier global |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenCode, Antigravity CLI, Kiro CLI (3.7.1 ou plus) | `~/.agents/skills/` |

```bash
mkdir -p ~/.claude/skills ~/.agents/skills
cp -r skills/cycle-dev ~/.claude/skills/
cp -r skills/cycle-dev ~/.agents/skills/
```

OpenCode lit les deux dossiers : une seule copie lui suffit. Pour un autre outil, consulter sa documentation.

`/ponytail:ponytail-review` (étape T8) vient d'un plugin tiers, utilisé seulement s'il est installé.

## Ajouter un skill

Un dossier par skill dans `skills/`, avec un fichier `SKILL.md` qui commence par `name` et `description`. Aucun secret, nom de client ou chemin privé.

## Licence

MIT, voir [LICENSE](LICENSE).

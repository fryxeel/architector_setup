# Architector Setup — Skill Claude Code

Un skill Claude Code qui apprend à l'IA à **installer un environnement de travail durable** sur un projet : un dossier où l'IA est un partenaire de réflexion, où toute la mémoire vit dans un contexte structuré, et où chaque décision est tracée.

> **L'IA assiste. L'humain décide. La documentation conserve la mémoire du projet.**

## Ce que ça fait

- **Monte la structure** d'un espace de travail projet où une IA travaille comme partenaire durable, pas comme assistant amnésique.
- **Cadre le rôle de l'IA** via un `CLAUDE.md` : elle produit et explore, le porteur du projet décide.
- **Centralise la mémoire** dans un dossier de contexte (un `.md` par sujet) au lieu de l'historique des conversations.
- **Trace les décisions et itérations** pour ne jamais reproposer une idée déjà refusée, ni contredire un choix antérieur.
- **Synthétise les sources existantes** (PDF, notes, code, exports Notion) au lieu de les recopier.
- **S'adapte à la taille du projet** : structure à plat pour un projet éditorial, sous-dossiers pour un projet produit/technique.

## C'est quoi un « Architector » ?

Un dossier de projet conçu pour qu'une IA y travaille comme un **partenaire durable**.

Le test de réussite : ouvrir une conversation neuve six semaines plus tard, et l'IA retrouve l'état exact du projet, les décisions prises et les pistes déjà écartées — sans avoir à tout réexpliquer.

## Anatomie

Quatre briques, toujours présentes (les noms exacts peuvent varier).

| Brique | Rôle | Fichier(s) |
| --- | --- | --- |
| **Point d'entrée** | Qui est l'IA, quel est le projet, comment travailler. Lu en premier. | `CLAUDE.md` |
| **Mémoire de contexte** | La connaissance durable du projet, découpée par sujet. | dossier `context/` |
| **Index de la mémoire** | Une ligne par fichier de contexte : où chercher quoi. | `MEMORY.md` |
| **Traçabilité** | Décisions validées + itérations sur les sujets ouverts. | `decisions.md`, `iterations_<sujet>.md` |

## Installation

Le skill vit dans le dossier des skills Claude Code, sous `architector_setup/` contenant `SKILL.md`.

**Option A — Skill global (tous les projets)**

```bash
git clone https://github.com/fryxeel/architector_setup.git ~/.claude/skills/architector_setup
```

**Option B — Skill de projet (un seul dépôt)**

```bash
# Depuis la racine du projet
mkdir -p .claude/skills
git clone https://github.com/fryxeel/architector_setup.git .claude/skills/architector_setup
```

**Vérifier**

```bash
ls ~/.claude/skills/architector_setup/SKILL.md
```

## Usage

Relancer Claude Code, puis dans une conversation :

- taper `/architector_setup` pour l'invoquer explicitement,
- ou simplement demander « crée-moi un architector pour ce projet » : le skill se déclenche tout seul grâce à sa description.

## Ce que couvre le SKILL.md

Le guide complet, en 11 sections :

| # | Section | Contenu |
| --- | --- | --- |
| 1 | Ce qu'est un Architector | La devise et les 3 idées qui le définissent |
| 2 | Anatomie | Les 4 briques + arborescence type |
| 3 | Procédure de création | Les étapes pas à pas |
| 4 | Le `CLAUDE.md` | Template du point d'entrée |
| 5 | Le dossier de contexte | Le principe directeur |
| 6 | **Organiser l'info** | Le cœur du savoir-faire (8 règles) |
| 7 | L'index `MEMORY.md` | Pointeurs uniquement, pas de fond |
| 8 | Traçabilité | Journal de décisions + fichiers d'itérations |
| 9 | Style d'écriture | Voix humaine, pas de tics LLM |
| 10 | Règles de comportement | Comment l'IA se conduit |
| 11 | Checklist de mise en route | Vérifier que rien ne manque |

## Structure du dépôt

```
architector_setup/
├── SKILL.md     ← le skill (frontmatter + guide complet en 11 sections)
└── README.md    ← ce fichier
```

## Mise à jour

```bash
cd ~/.claude/skills/architector_setup
git pull
```

## Publier ce skill (mainteneur)

```bash
cd ~/.claude/skills/architector_setup
git init
git add SKILL.md README.md
git commit -m "Skill architector_setup : environnement de travail IA"
git branch -M main
git remote add origin https://github.com/fryxeel/architector_setup.git
git push -u origin main
```

Ensuite, partage l'URL du dépôt et la section « Installation » à tes collègues.

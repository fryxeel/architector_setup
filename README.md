# Architector Setup — Skill Claude Code

Un skill Claude Code qui apprend à l'IA à **installer un environnement de travail durable** sur un projet : un dossier où l'IA est un partenaire de réflexion (elle produit, le porteur du projet décide), où toute la mémoire vit dans un contexte structuré, et où chaque itération et décision est tracée.

> **L'IA assiste. L'humain décide. La documentation conserve la mémoire du projet.**

---

## C'est quoi un « Architector » ?

Un Architector est un dossier de projet conçu pour qu'une IA y travaille comme un **partenaire durable**, pas comme un assistant amnésique relancé à zéro à chaque conversation.

Le test de réussite : ouvrir une conversation neuve six semaines plus tard, et l'IA retrouve l'état exact du projet, les décisions prises et les pistes déjà écartées — sans avoir à tout réexpliquer.

Le skill détaille comment monter ça : un point d'entrée `CLAUDE.md`, un dossier de contexte structuré, un index de mémoire, et la traçabilité des décisions et itérations.

---

## Contenu du dépôt

```
architector_setup/
├── SKILL.md     ← le skill lui-même (frontmatter + guide complet)
└── README.md    ← ce fichier
```

Le `SKILL.md` couvre, en 11 sections :

1. Ce qu'est un Architector
2. Son anatomie (les 4 briques + arborescence type)
3. La procédure de création pas à pas
4. Le template du `CLAUDE.md` (point d'entrée)
5. Le principe directeur du dossier de contexte
6. **Comment organiser l'info pour qu'une IA s'en serve et la restitue** (le cœur du savoir-faire)
7. L'index `MEMORY.md`
8. La traçabilité : journal de décisions + fichiers d'itérations
9. Le style d'écriture (voix humaine, pas de tics LLM)
10. Les règles de comportement de l'IA
11. Une checklist de mise en route

---

## Installation (pour tes collègues)

Le skill doit vivre dans le dossier des skills Claude Code, sous un dossier nommé `architector_setup` contenant `SKILL.md`.

### Option A — Skill global (disponible dans tous les projets)

```bash
# Cloner directement au bon endroit
git clone https://github.com/fryxeel/architector_setup.git ~/.claude/skills/architector_setup
```

Si le dépôt contient déjà le dossier `architector_setup/` à sa racine (et non les fichiers directement), cloner ailleurs puis copier :

```bash
git clone https://github.com/fryxeel/architector_setup.git /tmp/architector
mkdir -p ~/.claude/skills
cp -R /tmp/architector/architector_setup ~/.claude/skills/
```

### Option B — Skill de projet (disponible seulement dans un dépôt donné)

```bash
# Depuis la racine du projet concerné
mkdir -p .claude/skills
git clone https://github.com/fryxeel/architector_setup.git .claude/skills/architector_setup
```

### Vérifier l'installation

```bash
ls ~/.claude/skills/architector_setup/SKILL.md
```

Relancer Claude Code, puis dans une conversation :

- taper `/architector_setup` pour l'invoquer explicitement,
- ou simplement demander « crée-moi un architector pour ce projet » : le skill se déclenche tout seul grâce à sa description.

---

## Mise à jour

```bash
cd ~/.claude/skills/architector_setup
git pull
```

---

## Publier ce skill (pour le mainteneur)

Première mise en ligne, depuis le dossier du skill :

```bash
cd ~/.claude/skills/architector_setup
git init
git add SKILL.md README.md
git commit -m "Skill architector_setup : environnement de travail IA"
git branch -M main
git remote add origin https://github.com/fryxeel/architector_setup.git
git push -u origin main
```

Ensuite, partage simplement l'URL du dépôt et la section « Installation » ci-dessus à tes collègues.

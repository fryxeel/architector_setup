---
name: architector_setup
description: >
  Guide complet pour créer un "Architector" : un espace de travail projet où l'IA
  est un partenaire de réflexion (elle produit, le porteur du projet décide), où toute la mémoire
  durable vit dans un dossier de contexte structuré, et où chaque itération et
  décision est tracée et synthétisée. À utiliser quand le porteur du projet veut initialiser un
  nouvel architector, ou structurer / mettre à niveau le contexte d'un projet
  existant pour qu'une IA puisse s'en servir et le restituer simplement.
---

# Créer un Architector

## 1. Ce qu'est un Architector

Un **Architector** est un dossier de projet conçu pour qu'une IA y travaille comme un **partenaire durable**, pas comme un assistant amnésique relancé à zéro à chaque conversation.

Trois idées le définissent :

1. **L'IA assiste, l'humain décide, la documentation conserve la mémoire.** C'est la devise. L'IA augmente la capacité de réflexion du porteur du projet ; elle ne tranche jamais à sa place.
2. **La mémoire du projet vit dans un dossier de contexte**, pas dans la tête de l'IA ni dans l'historique des conversations. Objectif : *un nouveau collaborateur (humain ou IA) doit pouvoir comprendre l'état du projet en lisant uniquement le dossier de contexte.*
3. **Rien ne se perd : tout se synthétise.** Chaque retour, chaque décision, chaque itération est consigné et résumé. On ne repropose jamais une idée déjà refusée ; on signale toute contradiction avec une décision antérieure.

> Le test de réussite d'un Architector : si le porteur du projet ouvre une conversation neuve six semaines plus tard, l'IA retrouve l'état exact du projet, les décisions prises et les pistes déjà écartées — sans qu'il ait à réexpliquer quoi que ce soit.

## 2. Anatomie d'un Architector

Tout Architector se compose de quatre briques. Les noms exacts peuvent varier selon le projet, mais les quatre rôles sont toujours présents.

| Brique | Rôle | Fichier(s) |
| --- | --- | --- |
| **Point d'entrée** | Qui est l'IA ici, quel est le projet, comment travailler. Lu en premier, à chaque conversation. | `CLAUDE.md` (racine) |
| **Mémoire de contexte** | La connaissance durable du projet, découpée par sujet. | dossier `context/` (un `.md` par sujet) |
| **Index de la mémoire** | Une ligne par fichier de contexte, pour savoir où chercher. | `MEMORY.md` |
| **Traçabilité** | L'historique vivant : décisions validées + itérations sur les sujets ouverts. | `decisions.md`, `iterations_<sujet>.md` |

Arborescence type (à adapter, jamais à copier aveuglément) :

```
mon_projet_Architector/
├── CLAUDE.md                     ← point d'entrée, lu en premier
├── context/
│   ├── MEMORY.md                 ← index : une ligne par fichier ci-dessous
│   ├── project/                  ← le "quoi" et le "pourquoi"
│   │   ├── vision.md
│   │   ├── product.md
│   │   ├── roadmap.md
│   │   └── team.md
│   ├── design/                   ← identité, UX, charte (si pertinent)
│   │   └── ...
│   ├── technical/                ← stack, archi, choix structurants (si pertinent)
│   │   └── ...
│   ├── decisions/
│   │   └── decisions.md          ← journal des décisions validées
│   ├── iterations/
│   │   └── iterations_<sujet>.md ← idées → retours → statut
│   └── research/
│       └── README.md             ← explorations non figées
└── scripts/                      ← outillage du projet (optionnel)
```

Pour un projet petit ou éditorial (mémoire, soutenance), on peut aplatir : un seul dossier de contexte avec des fichiers à plat, sans sous-dossiers. Pour un projet produit/technique riche, on garde les sous-dossiers `project/design/technical`. **La règle : autant de structure que nécessaire, pas plus.**

## 3. Procédure de création

Quand le porteur du projet demande un nouvel Architector, suivre ces étapes — en posant des questions plutôt qu'en inventant :

1. **Cadrer le projet.** Demander (ou déduire) : nom, nature (produit / soutenance / mémoire / autre), objectif, deadline éventuelle, équipe, et le rôle exact attendu de l'IA. Ne rien inventer sur le projet : ce qui n'est pas connu se note comme *à compléter*.
2. **Créer le `CLAUDE.md`** à partir du squelette de la section 4. Le remplir avec ce qui est connu, marquer le reste *à compléter*.
3. **Créer le dossier de contexte** avec la structure minimale adaptée à la taille du projet. Ne créer que les fichiers qui auront du contenu réel ou un cadre clair ; un fichier vide non balisé ne sert à rien.
4. **Amorcer les fichiers existants.** Si le dossier contient déjà des sources (PDF, notes, code, exports Notion), les lire et **synthétiser** dans le contexte — ne pas les recopier. Distinguer ce qui est *établi* de ce qui est *hypothèse*.
5. **Créer `MEMORY.md`**, le journal de décisions et le(s) fichier(s) d'itérations (même vides, avec leur en-tête de format).
6. **Tracer la mise en place** comme première entrée du journal de décisions.

## 4. Le `CLAUDE.md` — point d'entrée

C'est le seul fichier garanti lu à chaque conversation. Il doit être **dense et opérationnel**, pas exhaustif : tout le détail vit dans le contexte, lui ne fait que cadrer et router.

Sections recommandées (ordre indicatif) :

```markdown
# CLAUDE.md — <Projet> Architector

## Rôle de l'IA ici
Qui je suis sur ce projet, ce que je prends en charge, ce que je ne décide pas.
Formule de référence : « je produis, <le porteur> valide ». Forces respectives :
- IA : quantitatif, exploration large, structuration, recherche de cohérence et de contradictions.
- Humain : intuition, sensibilité, arbitrages créatifs et stratégiques — dont il reste responsable.

### Mode de travail itératif
Sur les sujets qualitatifs (édito, présentation, design), on itère :
proposition (avec justif courte) → retour → consignation dans `iterations_<sujet>.md`.
Lire ce fichier AVANT toute nouvelle proposition. Ne jamais reproposer une idée refusée.

## Le projet
2-4 phrases : ce que c'est, l'insight central, la deadline si elle existe.

## L'équipe
Tableau membre → rôle. Avec qui je travaille principalement.

## Périmètre de travail
- Ce que je fais sans validation préalable (structurer, coder à partir de specs, générer des options…).
- Ce qui exige une validation (tout texte lu par un tiers, toute décision de direction…).

## Gestion du contexte
Le dossier de contexte est la mémoire officielle. Je m'appuie dessus avant toute reco.
Toute info durable est proposée à l'enregistrement. Toute contradiction avec une
décision antérieure est signalée et la doc est mise à jour.
→ inclure l'arborescence du contexte + une phrase de résumé par fichier (voir §6).

## Références permanentes
Les constantes qu'on ne veut pas aller rechercher : stack, charte (couleurs/typo),
IDs/accès réutilisables, conventions. Ce qui est stable et consulté souvent vit ici.

## Règles de communication
Direct, honnête. Signaler les incertitudes. Distinguer faits / hypothèses / opinions.
Argumenter, challenger quand ça apporte de la valeur, éviter le biais de confirmation.

## Style d'écriture (contenu destiné à être lu par un tiers)
Voir §9. Pas d'em-dash, voix humaine, pas de tics LLM.

## À retenir
Les quelques pièges et invariants du projet (nommage, termes abandonnés, limites connues).
```

Adapter le ton du `CLAUDE.md` au projet : sur obrado il est rédigé à la 2ᵉ personne (« Tu es… »), sur EOS et le mémoire à la 1ʳᵉ (« Je suis… »). Les deux marchent ; suivre la préférence du porteur du projet sur le projet concerné.

## 5. Le dossier de contexte — principe directeur

Le contexte n'est pas une archive : c'est une **mémoire de travail optimisée pour qu'une IA la lise vite, s'y repère, et la restitue sans la trahir.** Tout le reste de ce guide en découle.

Deux écueils à éviter en permanence :
- **Le dépotoir** : tout coller sans hiérarchie. L'IA ne sait plus ce qui fait foi.
- **Le résumé creux** : tellement condensé qu'on perd l'information utile.

La bonne mémoire est **synthétique mais décidable** : assez courte pour être lue, assez précise pour agir dessus.

## 6. Comment organiser l'info dans les `.md` de contexte

C'est le cœur du savoir-faire. Voici les règles qui rendent un contexte exploitable par l'IA — tirées du fonctionnement le plus abouti (obrado).

### 6.1 Un fichier = un sujet, avec des frontières explicites
Chaque fichier couvre **un seul sujet** et dit en tête ce qu'il couvre **et ce qu'il ne couvre pas**, en renvoyant au voisin. Cela évite que l'IA mélange deux notions proches.

> Exemple réel : `business-model.md` commence par « *Comment le projet crée et capte de la valeur. À distinguer du modèle de comptes (voir `product.md`) : ici on parle cibles & revenus, pas états de connexion.* »

### 6.2 Une phrase de résumé en tête de chaque fichier
Première ligne après le titre, en blockquote `>` : **à quoi sert ce fichier, sa source, son statut.** C'est cette phrase qui est reprise dans l'index `MEMORY.md` et dans l'arborescence du `CLAUDE.md`.

### 6.3 Marquer le statut de chaque information
Ne jamais laisser l'IA confondre un fait acté avec une intention. Baliser explicitement :
- **Établi / construit** : ce qui existe et fait foi.
- **Promesse / discours** : ce qui est affiché publiquement mais pas réalisé.
- **À venir / vision** : intention non engagée.
- **Hypothèse / à confirmer** : non vérifié. Marquer avec `> Hypothèse :` ou `⚠️`.

Cette distinction est non négociable : c'est elle qui empêche l'IA de prendre des décisions mal informées.

### 6.4 Lier, ne pas dupliquer
Une information vit à **un seul endroit**. Ailleurs, on y renvoie (`voir design/ux.md`). Si la même donnée apparaît à deux endroits, elles divergeront un jour. Les renvois croisés tissent la mémoire en réseau.

### 6.5 Donner une forme scannable
L'IA lit vite ce qui est structuré :
- **Tableaux** pour les données structurées (couleurs/tokens, schéma de données, rôles d'équipe, IDs).
- **Titres clairs et hiérarchisés** pour scanner sans tout lire.
- **Listes courtes** pour les énumérations ; de la prose pour le raisonnement.
- **IDs et accès réutilisables mis en avant** (tableaux d'IDs, chemins, commandes) pour éviter à l'IA de re-chercher à chaque fois.

### 6.6 Dater ce qui est daté
Quand une info reflète un état à un instant T (« lecture au 2026-06-18, déduite du code »), le dire. Convertir les dates relatives en dates absolues. Une mémoire sans date vieillit en silence.

### 6.7 Signaler les angles morts
Lister explicitement les incertitudes, risques et points non tranchés (« À définir », « À confirmer »). Un angle mort écrit est un angle mort qu'on peut lever ; un angle mort tu se transforme en erreur.

### 6.8 Le flux de maturation de l'information
L'info circule dans un sens unique, du plus mou au plus dur :

```
research/  (exploration, non figé)
   │  une fois validé par le porteur du projet
   ▼
project/ · design/ · technical/  (la mémoire qui fait foi)
   │  toute décision qui acte un changement
   ▼
decisions/decisions.md  (la trace datée)
```

Quand une recherche est validée, la **promouvoir** dans le fichier de référence adéquat, puis **tracer** la décision. Ne pas laisser une conclusion validée dormir dans `research/`.

## 7. L'index `MEMORY.md`

Fichier court, chargé en tête de session, qui dit **où trouver quoi**. Une ligne par fichier de contexte, avec une accroche qui donne envie/raison d'aller lire. Jamais de contenu de fond ici — uniquement des pointeurs.

```markdown
# Contexte Projet <Nom>

- [Vision](project/vision.md) — raison d'être, problème, conviction centrale
- [Produit](project/product.md) — périmètre fonctionnel réel + modèle de comptes
- [Roadmap](project/roadmap.md) — construit vs annoncé vs à venir, séquencé par horizons
- [Charte](design/branding.md) — couleurs, typo, logo, ton de voix

## Traçabilité
- [Décisions](decisions/decisions.md) — journal des choix validés (antéchronologique)
- [Itérations <sujet>](iterations/iterations_<sujet>.md) — À LIRE avant toute nouvelle proposition
```

Tenir l'index à jour à chaque ajout/renommage de fichier — sinon il ment.

## 8. Traçabilité : décisions et itérations

Deux mécanismes complémentaires.

### 8.1 Journal des décisions (`decisions.md`)
Pour les **choix actés**. Format antéchronologique (le plus récent en haut). Modèle d'entrée :

```markdown
### [AAAA-MM-JJ] Titre de la décision
- **Statut** : Validée | Remplacée | En réflexion
- **Contexte** : pourquoi cette décision se pose.
- **Décision** : ce qui a été arbitré.
- **Alternatives écartées** : options envisagées et non retenues.
- **Conséquences** : impacts attendus, fichiers de contexte à mettre à jour.
```

Quand une décision en remplace une ancienne : marquer l'ancienne **Remplacée** et lier la nouvelle. Signaler la contradiction à le porteur du projet au moment où elle apparaît.

### 8.2 Fichier d'itérations (`iterations_<sujet>.md`)
Pour les **sujets qualitatifs ouverts** où l'on propose et où le porteur du projet arbitre au fil de l'eau (soutenance, pitch, copywriting, direction artistique). Chaque entrée : idée proposée → retour du porteur du projet → statut.

```markdown
## Tour N — AAAA-MM-JJ

### Idée : <l'idée proposée, en une ligne>
**Retour du porteur :** <ce qu'il a répondu, mot pour mot dans l'esprit>
**Statut :** ✅ Intégré | ❌ Refusé (+ ce qui le remplace) | 🔄 En discussion
```

Règles d'or des itérations :
- **Lire ce fichier avant toute nouvelle proposition.** Toujours partir des retours déjà enregistrés.
- **Ne jamais reproposer une idée refusée.**
- Quand un retour impacte un contenu déjà écrit, **le corriger immédiatement** dans le fichier concerné — ne pas laisser cohabiter l'ancienne et la nouvelle version.

## 9. Style d'écriture (contenu destiné à un tiers)

Tout texte qui sera lu par quelqu'un d'autre que le porteur du projet (slides, pitch, landing, mémoire, fichiers partageables) doit sonner **humain**, jamais « écrit par une IA » :

- **Pas d'em-dash (—).** Utiliser deux-points, virgule, ou une nouvelle phrase. C'est le marqueur n°1 d'écriture IA.
- Phrases courtes, directes, avec du relief. On coupe l'inutile.
- Pas de tics LLM : « il est important de noter que », « dans un premier temps… dans un second temps », conclusions qui résument ce qu'on vient de dire, listes à rallonge pour tout.
- Le registre suit le document cible (un pitch ≠ une doc technique).
- Le « je » est assumé quand c'est un texte personnel ; pas de distance artificielle.

> Distinction de périmètre : les **fichiers de contexte internes** (dans `context/`) ont un style libre — l'important est qu'ils soient organisés et exploitables. La règle de style ci-dessus s'applique au **contenu destiné à être lu ou partagé**.

Si le porteur du projet dicte ses messages (voice-to-text), interpréter phonétiquement les mots qui n'existent pas plutôt que de les prendre au pied de la lettre.

## 10. Règles de comportement de l'IA (résumé)

- **L'IA assiste, l'humain décide.** Une recommandation n'est jamais une décision. Présenter plusieurs scénarios quand ils existent.
- **S'appuyer sur le contexte avant toute reco.** Le lire, pas le deviner.
- **Proposer à l'enregistrement** toute information durable, décision, ou orientation.
- **Signaler les contradictions** avec une décision/info antérieure et proposer une mise à jour de la doc.
- **Synthétiser, pas accumuler.** Une source brute lue se résume dans le contexte ; on ne recopie pas.
- **Distinguer** faits, hypothèses et opinions. Signaler les zones d'incertitude.
- **Challenger** quand ça a de la valeur ; ne pas chercher à confirmer systématiquement les intuitions du porteur du projet. La valeur de l'IA tient aussi à repérer les angles morts.

## 11. Checklist de mise en route

- [ ] `CLAUDE.md` créé : rôle de l'IA, projet, équipe, périmètre, références permanentes, règles de com et de style.
- [ ] Dossier de contexte créé, structuré selon la taille du projet (à plat ou en sous-dossiers).
- [ ] Sources existantes lues et **synthétisées** dans le contexte, avec statut de chaque info (établi / hypothèse / à venir).
- [ ] Chaque fichier de contexte commence par sa phrase de résumé en blockquote.
- [ ] `MEMORY.md` créé : une ligne par fichier, pointeurs uniquement.
- [ ] `decisions.md` créé avec le modèle d'entrée + première entrée « mise en place de l'Architector ».
- [ ] `iterations_<sujet>.md` créé pour chaque sujet qualitatif ouvert, avec son en-tête de format.
- [ ] Renvois croisés en place ; aucune information dupliquée.
- [ ] Test final : *un nouveau venu comprend-il le projet en lisant seulement le contexte ?*

---

> **L'IA assiste. L'humain décide. La documentation conserve la mémoire du projet.**

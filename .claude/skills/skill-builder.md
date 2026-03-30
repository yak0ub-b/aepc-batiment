---
name: skill-builder
description: Créer un nouveau skill Claude Code pour le projet AEPC Bâtiment, en suivant le format et les conventions du projet.
---

## Objectif
Générer un fichier `.md` de skill Claude Code bien structuré et le sauvegarder dans `.claude/skills/`, prêt à être utilisé immédiatement.

## Arguments
- `nom` : nom du skill en kebab-case (ex: `generer-devis`, `audit-seo`)
- `description` : ce que fait le skill en une phrase
- `objectif` : description détaillée de ce que le skill doit accomplir

## Processus
1. **Lire les skills existants** dans `.claude/skills/` pour apprendre les conventions :
   - `modifier-contenu.md`
   - `ajouter-section.md`
   - Ce fichier lui-même (`skill-builder.md`)
2. **Lire les patterns du design system** dans `index.html` (Grep sur les classes, couleurs, composants) si le skill concerne le frontend
3. **Générer le fichier** `.claude/skills/<nom>.md` avec la structure ci-dessous
4. **Confirmer** : afficher le chemin du fichier créé et un résumé des arguments/règles

## Structure du fichier à générer

```markdown
---
name: <nom>
description: <description courte>
---

## Objectif
<ce que fait le skill>

## Arguments
- `arg1` : description
- `arg2` : description

## Processus
1. Étape 1
2. Étape 2
...

## Règles absolues
- Règle 1
- Règle 2

## Output attendu
- Ce que l'utilisateur voit à la fin
```

## Règles absolues
- Toujours inclure le frontmatter YAML (`---` + `name` + `description` + `---`)
- Toujours inclure une section **Règles absolues** avec au moins 3 règles
- Toujours inclure une section **Output attendu**
- Si le skill touche à `index.html` : inclure les contraintes du design system (couleurs, polices, touch effects)
- Nom du fichier = `nom` du skill en kebab-case + `.md`
- Sauvegarder dans `.claude/skills/<nom>.md`

## Output attendu
- Fichier `.claude/skills/<nom>.md` créé
- Message : "Skill `<nom>` créé dans `.claude/skills/<nom>.md`"
- Résumé des arguments et des règles principales

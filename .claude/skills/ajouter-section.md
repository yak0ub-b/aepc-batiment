---
name: ajouter-section
description: Générer une nouvelle section HTML à insérer dans index.html, en respectant le design system AEPC Bâtiment.
---

## Objectif
Créer une `<section>` complète et prête à insérer dans `index.html`, cohérente avec le design system existant (couleurs, typographie, espacement, effets touch).

## Arguments
- `type` : `stats` | `cards` | `gallery` | `cta` | `texte-libre` | `faq` | `equipe`
- `titre` : le H2 de la section (en français)
- `contenu` : liste de cartes / textes / items à intégrer
- `position` : avant quelle section insérer (ex: "avant #avis", "avant footer")

## Design system — contraintes absolues

### Couleurs (uniquement ces valeurs)
| Usage | Valeur |
|---|---|
| Accent principal | `#E8560C` |
| Fond principal | `#0D0D0D` |
| Surface (cards) | `#1A1A1A` |
| Elevated | `#242424` |
| Texte principal | `#F5F5F5` |
| Texte secondaire | `#A0A0A0` |

En Tailwind : `bg-dark`, `bg-surface`, `bg-elevated`, `text-brand`, `text-text-main`, `text-text-muted`, `border-brand`

### Typographie
- Headings H2/H3 : `font-display` (Oswald), `font-bold`, `style="letter-spacing: -0.03em;"`
- Label au-dessus du H2 : `text-brand text-xs font-semibold uppercase tracking-widest`
- Corps : `font-body` (DM Sans), `style="line-height: 1.7;"`

### Espacement
- Section : `py-24` (desktop) → `py-16` sur mobile via le CSS existant
- Container : `max-w-6xl mx-auto px-6`
- Cards gap : `gap-5` ou `gap-6`

### Cards
- Fond : `bg-surface rounded-2xl p-7`
- Bordure : `border border-white/[0.06]`
- Classe CSS : `service-card` (hover + touch déjà définis dans le CSS global)

### Boutons
- Primary : `<a class="btn-primary bg-brand text-white font-semibold px-6 py-3 rounded-xl">`
- Outline : `<a class="btn-outline border border-white/20 text-text-main font-semibold px-6 py-3 rounded-xl">`

### Icônes
- SVG inline uniquement (pas de librairie)
- Taille standard : `w-6 h-6 text-brand`
- Container icône : `w-12 h-12 bg-brand/10 border border-brand/20 rounded-xl flex items-center justify-center`

### Effets touch (obligatoire sur toutes les cards cliquables)
- Ajouter la classe `service-card` sur les cards pour bénéficier des effets touch/hover déjà définis

## Processus
1. Lire `index.html` (Grep) pour localiser la position d'insertion
2. Générer la section HTML complète
3. Insérer via Edit tool à la position demandée
4. Lancer le serveur si besoin : `node serve.mjs`
5. Screenshot + vérification visuelle

## Output attendu
- Section HTML complète, insérable directement
- Classes Tailwind + design system AEPC
- Cards avec classe `service-card` si interactives
- Screenshot de confirmation après insertion

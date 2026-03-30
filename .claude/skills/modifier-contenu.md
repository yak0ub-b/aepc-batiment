---
name: modifier-contenu
description: Modifier du contenu existant dans index.html (avis clients, photos, textes, coordonnées) sans toucher au design.
---

## Objectif
Mettre à jour du contenu dans le site AEPC Bâtiment sans altérer les classes CSS, la structure HTML, ni le design system.

## Arguments
- `type` : `avis` | `photo` | `contact` | `texte` | `service`
- `cible` : la section ou l'élément concerné (ex: "avis Loriane Charlot", "photo salle-de-bain-2", "numéro de téléphone")
- `contenu` : la nouvelle valeur à insérer

## Processus
1. Lire `index.html` en entier pour localiser précisément l'élément à modifier
2. Identifier le bloc exact (texte, `src`, `href`, `alt`) à changer
3. Appliquer uniquement la modification demandée — rien d'autre
4. Si c'est une photo : vérifier que le fichier cible existe dans `images/realisations/` avant de modifier le `src`
5. Si c'est un avis : conserver la structure HTML (étoiles, nom, texte, date) — changer uniquement le contenu textuel

## Règles absolues
- Ne JAMAIS modifier les classes CSS Tailwind ou les styles inline
- Ne JAMAIS ajouter ou supprimer des balises HTML
- Ne JAMAIS changer la structure des sections
- Couleurs uniquement via les classes existantes (`text-brand`, `bg-brand`, `text-text-muted`, etc.)
- Polices uniquement via les classes existantes (`font-display`, `font-body`)
- Après modification d'une photo : vérifier que `alt` décrit bien le nouveau contenu

## Exemples d'utilisation
```
/modifier-contenu type=contact cible="numéro de téléphone" contenu="06 12 34 56 78"
/modifier-contenu type=avis cible="Loriane Charlot" contenu="Excellent travail sur ma cuisine..."
/modifier-contenu type=photo cible="salle-de-bain-2" contenu="salle-de-bain-4.png"
```

## Output attendu
- Modification directe dans `index.html` via Edit tool
- Confirmation : "Modifié : [élément] → [nouvelle valeur]"
- Si photo : vérification que le fichier existe bien

# Synchronisation Veille — Guide d'intégration

## 📝 Vue d'ensemble

Ce système automatise la publication de vos fiches de veille Markdown (dans `01-VEILLE/`) vers le site Praestria.

**Flux :**
```
01-VEILLE/ARTICLES/ + REGLEMENTATIONS/
    ↓ (Markdown files)
    ↓ script: sync-veille.mjs
    ↓ (Parse + Convert)
    ↓
src/data/veille-feed.json
    ↓ (Read by site)
    ↓
https://praestria.com/fr/veille/  ✅ Publié !
```

## 🚀 Utilisation rapide

### 1️⃣ Créer une fiche de veille

Créez un fichier Markdown dans `01-VEILLE/ARTICLES/` ou `01-VEILLE/REGLEMENTATIONS/` :

**Exemple :** `01-VEILLE/ARTICLES/2026-07-09_dgec-electrification.md`

```markdown
# Électrifions la France — Campagne de communication DGEC

**Source** : DGEC / Ministère de l'Écologie  
**Date** : 2026-06-22  
**URL** : https://www.ecologie.gouv.fr/presse/electrifions-france-...  
**Catégorie** : Énergie & Électrification  

## Résumé
Campagne nationale de communication pour promouvoir l'électrification des usages, levier clé de la transition écologique et indépendance énergétique.

## Impact Praestria
Impact élevé : nouvelle dynamique de marché vers électrification. Opportunités pour les solutions CRM secteur énergie.

## Actions
- [ ] Analyser implications concurrentielles
- [ ] Identifier prospects concernés
```

### 2️⃣ Synchroniser les fiches vers le site

```bash
cd /Users/bastiengaboriau/Desktop/Veille\ Praestria/03-SITE_PRAESTRIA_PROJECT

# Option A : Via npm script
npm run sync:veille

# Option B : Direct
node scripts/sync-veille.mjs
```

### 3️⃣ Vérifier et builder

```bash
npm run build      # Compile le site (export statique)
npm run dev        # Vérifier localement
```

### 4️⃣ Publier

Le site avec les nouvelles fiches est prêt à être uploadé sur OVH Web Hosting.

---

## 🔌 Automatisation GitHub Actions (optionnel)

Pour synchroniser **automatiquement** à chaque push dans `01-VEILLE/` :

Créer `.github/workflows/sync-veille.yml` :

```yaml
name: Sync Veille → Site

on:
  push:
    paths:
      - '01-VEILLE/ARTICLES/**'
      - '01-VEILLE/REGLEMENTATIONS/**'
    branches:
      - main

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Sync Veille
        working-directory: ./03-SITE_PRAESTRIA_PROJECT
        run: |
          node scripts/sync-veille.mjs
      
      - name: Build Site
        working-directory: ./03-SITE_PRAESTRIA_PROJECT
        run: npm run build
      
      - name: Commit & Push changes
        run: |
          git config user.name "Veille Bot"
          git config user.email "veille@praestria.local"
          git add -A
          git commit -m "🔄 Sync Veille — Auto-update from 01-VEILLE/" || true
          git push
```

---

## 📋 Format obligatoire des fiches

Le script parse le format Markdown suivant :

```markdown
# [Titre de l'actualité]

**Source** : [Organisme / Ministère]  
**Date** : YYYY-MM-DD  
**URL** : [lien direct]  
**Catégorie** : [voir ci-dessous]  

## Résumé
[1-2 lignes maximum]

## Impact Praestria
[Impacts directs et indirects]

## Actions
- [ ] Action 1
- [ ] Action 2
```

### Catégories reconnues

| Catégorie | Mappe vers segment |
|-----------|---|
| `Énergie & Électrification` | `marches` |
| `RGPD & Conformité` | `marches` |
| `CEE` | `cee` |
| `Carburants` | `carburants` |
| `Fournisseurs` | `fournisseurs` |

---

## 🔧 Fichiers générés/modifiés

- `src/data/veille-feed.json` — Feed principal de veille (READ-ONLY après sync)
- `scripts/sync-veille.mjs` — Script de synchronisation

---

## 🐛 Dépannage

### ❌ "Fichier pas reconnu"
- Vérifier le format Markdown
- Vérifier que la date est au format `YYYY-MM-DD`
- Vérifier que `**Source**`, `**Date**`, `**URL**` sont présents

### ❌ "Les fiches ne s'affichent pas"
1. Exécuter `npm run sync:veille`
2. Vérifier `src/data/veille-feed.json` contient les items
3. Faire `npm run build` et vérifier localement
4. Checker la console du navigateur pour erreurs

### ✅ "Tout fonctionne !"
Les fiches apparaissent automatiquement sur https://praestria.com/fr/veille/ après build + publication.

---

## 📊 Statistiques

Après sync, vérifier :

```bash
cat src/data/veille-feed.json | jq 'length'
# Nombre total de fiches
```

---

**Dernière mise à jour** : 2026-07-09

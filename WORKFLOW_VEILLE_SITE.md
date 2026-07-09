# 🔄 Workflow Veille Réglementaire → Site Praestria

Récapitulatif complet du flux de publication de la veille réglementaire.

---

## 📊 Architecture complète

```
┌──────────────────────────────────────────────────────────────┐
│ 01-VEILLE (Gestion centralisée de la veille)                │
│                                                              │
│  ├── ARTICLES/                                              │
│  │   ├── 2026-07-09_dgec-electrification.md                │
│  │   ├── 2026-07-08_cre-marches.md                          │
│  │   └── INDEX.md                                           │
│  │                                                           │
│  ├── REGLEMENTATIONS/                                        │
│  │   ├── 2026-07-09_directive-eu-energie.md                │
│  │   └── INDEX.md                                           │
│  │                                                           │
│  ├── AGENT_VEILLE_REGLEMENTAIRE.md                         │
│  ├── SLACK_SETUP.md                                         │
│  └── .env.example                                           │
└──────────────────────────────────────────────────────────────┘
         ↓ (npm run sync:veille)
         ↓ (Parse Markdown + Convert to JSON)
┌──────────────────────────────────────────────────────────────┐
│ 03-SITE_PRAESTRIA_PROJECT                                    │
│                                                              │
│  src/data/veille-feed.json ← Fiches synchronisées           │
│  scripts/sync-veille.mjs ← Script de synchronisation        │
│  package.json ← npm scripts                                 │
└──────────────────────────────────────────────────────────────┘
         ↓ (npm run build)
         ↓ (Export statique Next.js)
┌──────────────────────────────────────────────────────────────┐
│ out/ (Export statique)                                       │
│  fr/veille/ → HTML compilé                                  │
│  en/veille/ → English version                               │
└──────────────────────────────────────────────────────────────┘
         ↓ (Upload sur OVH)
┌──────────────────────────────────────────────────────────────┐
│ 🌐 https://praestria.com/fr/veille/  ✅ PUBLIÉ             │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔔 Flux avec Slack (automatisé)

```
New fiche created in 01-VEILLE/ARTICLES/
       ↓
Agent détecte → crée fiche + remplit INDEX.md
       ↓
Slack notification automatique
       ↓ (@Vous @Maxime)
#veille-praestria channel
       ↓
npm run sync:veille (manual ou CI/CD)
       ↓
Fiche apparaît sur le site
```

---

## 📋 Étapes pour publier une fiche

### 1️⃣ Créer le fichier Markdown

**Localisation** : `01-VEILLE/ARTICLES/` ou `01-VEILLE/REGLEMENTATIONS/`

**Nom** : `YYYY-MM-DD_titre-court.md`

**Contenu (obligatoire)** :
```markdown
# Titre de l'actualité

**Source** : Organisme  
**Date** : YYYY-MM-DD  
**URL** : https://...  
**Catégorie** : [Voir categories list]

## Résumé
[1-2 lignes]

## Impact Praestria
[Impacts]

## Actions
- [ ] A faire
```

### 2️⃣ Mettre à jour INDEX.md

Ajouter une entrée au tableau dans `01-VEILLE/ARTICLES/INDEX.md` ou `01-VEILLE/REGLEMENTATIONS/INDEX.md` :

| Date | Source | Sujet | Catégorie | URL |
|------|--------|-------|-----------|-----|
| 2026-07-09 | DGEC | Électrifions la France | Énergie | https://... |

### 3️⃣ Synchroniser vers le site

```bash
cd 03-SITE_PRAESTRIA_PROJECT
npm run sync:veille
```

La fiche est maintenant dans `src/data/veille-feed.json`.

### 4️⃣ Builder et publier

```bash
npm run build      # Génère le site statique
npm run dev        # Vérifier localement
# Upload 'out/' sur OVH
```

### 5️⃣ Vérifier sur le site

https://praestria.com/fr/veille/ ← La fiche apparaît ! ✅

---

## 🎯 Catégories de veille

| Catégorie | Sous-domaines | Slug |
|-----------|---|---|
| **⚖️ Conformité réglementaire** | RGPD, Protection données, Droit consommation | `marches` |
| **⚡ Énergie & Électrification** | Directives EU, PPE, CRE, Électrification | `marches` |
| **🔒 Cybersécurité** | Normes, Incidents, Certifications | `marches` |
| **💼 CRM & Digitalisation** | Standards, Interopérabilité, Tech | `fournisseurs` |
| **📊 CEE** | Certificats d'Énergie, Dispositif CEE | `cee` |
| **🚗 Carburants** | Régulation carburants, Distribution | `carburants` |

---

## 🔌 Intégration Slack

Configuration dans `.env.production` :

```bash
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T.../B.../...
SLACK_CHANNEL=#veille-praestria
SLACK_MENTIONS_URGENT=U0B5DQ3FMDG U0B5BNN9S06
SLACK_ENABLED=true
```

L'agent envoie automatiquement une notification Slack quand :
- ✅ Nouvelle fiche créée
- ✅ INDEX.md mis à jour
- ✅ Impact "CRITIQUE" détecté
- ✅ Fiche publiée sur le site

---

## 📁 Fichiers clés

| Fichier | Rôle |
|---------|------|
| `01-VEILLE/AGENT_VEILLE_REGLEMENTAIRE.md` | Instructions agent |
| `01-VEILLE/ARTICLES/` | Articles et actualités |
| `01-VEILLE/REGLEMENTATIONS/` | Textes réglementaires |
| `03-SITE_PRAESTRIA_PROJECT/scripts/sync-veille.mjs` | Script sync |
| `03-SITE_PRAESTRIA_PROJECT/src/data/veille-feed.json` | Feed principal du site |
| `03-SITE_PRAESTRIA_PROJECT/package.json` | npm scripts |

---

## 🚀 Quick commands

```bash
# Créer et sync une nouvelle fiche en 3 commandes
cd /Users/bastiengaboriau/Desktop/Veille\ Praestria

# 1. Ajouter fiche Markdown
echo "# New Item" > 01-VEILLE/ARTICLES/2026-07-09_test.md

# 2. Synchroniser
cd 03-SITE_PRAESTRIA_PROJECT && npm run sync:veille

# 3. Builder et vérifier
npm run build && npm run dev
# Ouvrir http://localhost:3000/fr/veille/
```

---

## 📞 Support / Questions

Voir les fichiers :
- `01-VEILLE/SLACK_SETUP.md` — Configuration Slack
- `01-VEILLE/AGENT_VEILLE_REGLEMENTAIRE.md` — Agent instructions
- `SYNC_VEILLE_GUIDE.md` — Détails techniques sync

---

**Dernière mise à jour** : 2026-07-09

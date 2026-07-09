# 🚀 Guide Déploiement OVH

> Déployer la veille synchronisée sur praestria.com

---

## 📋 Prérequis

✅ **Git & SSH**
```bash
# Vérifier la clé SSH pour GitHub
ssh -T git@github.com
# Output: Hi bastiengaboriau! You've successfully authenticated...
```

✅ **Node.js 20+ & npm**
```bash
node --version  # v20+
npm --version   # 9+
```

✅ **OVH FTP/SFTP Credentials**
- Host: `ftp.praestria.com`
- User: `bastiengaboriau`
- Password: (See OVH console)
- Remote path: `/www/veille-build/` (or wherever on OVH)

---

## 🔄 Workflow de Déploiement

### 1️⃣ Build Localement (Dev/Test)

```bash
cd /Users/bastiengaboriau/Desktop/Veille\ Praestria/03-SITE_PRAESTRIA_PROJECT

# Sync + Build
npm run sync:veille:build

# ✅ Output généré dans: out/
ls -la out/
```

**Output attendu:**
```
out/
├── fr/veille/          (Page FR)
├── en/veille/          (Page EN)
├── fr/
├── en/
├── _next/              (Compiled assets)
└── ...autres pages...
```

---

### 2️⃣ Déploiement OVH (Manual)

#### Option A : SFTP (Recommandé)

```bash
# Depuis le dossier du build
cd 03-SITE_PRAESTRIA_PROJECT/out

# Connexion SFTP
sftp bastiengaboriau@ftp.praestria.com

# Commandes SFTP:
put -r ./* /www/veille-build/    # Copier tout le contenu

# Vérifier
ls /www/veille-build/fr/veille/
exit
```

#### Option B : scp

```bash
cd 03-SITE_PRAESTRIA_PROJECT

scp -r out/* bastiengaboriau@ftp.praestria.com:/www/veille-build/
```

#### Option C : OVH Control Panel

1. Se connecter à https://www.ovh.com/manager/
2. Naviguer vers Web Hosting
3. Uploader les fichiers via le gestionnaire FTP web

---

### 3️⃣ Configuration OVH (One-Time)

**Route `/fr/veille/` vers `out/fr/veille/`**

Dans OVH Control Panel:
- Aller à **Domaines** → **praestria.com**
- **Répertoires racine** 
- Ajouter:
  - **Route:** `/veille/`
  - **Cible:** `/www/veille-build/fr/veille/`
  - **SSL:** Activé ✅

---

### 4️⃣ Vérification Post-Déploiement

```bash
# Vérifier la page live
curl https://praestria.com/fr/veille/

# Vérifier les assets
curl https://praestria.com/_next/static/...
```

---

## ⚙️ CI/CD Automatisé (GitHub Actions)

### Setup Slack Webhook (si pas déjà fait)

1. Aller au repo `bastiengaboriau/veille-praestria`
2. **Settings** → **Secrets and variables** → **Actions**
3. Ajouter:
   - **Name:** `SLACK_WEBHOOK_URL`
   - **Value:** (Votre Slack webhook URL - voir [SLACK_SETUP.md](01-VEILLE/SLACK_SETUP.md))

### Workflow Automatique

Chaque fois qu'on **push** vers `01-VEILLE/ARTICLES/` :

```mermaid
graph LR
    A["Push fiche MD"] -->|Déclenche| B["GitHub Actions"]
    B -->|1. Sync| C["Parse Markdown"]
    C -->|2. Build| D["Next.js Build"]
    D -->|3. Notify| E["Slack Alert"]
    E -->|Upload| F["OVH (Manual)"]
```

**Vérifier le workflow:**
- https://github.com/bastiengaboriau/veille-praestria/actions

---

## 📝 Ajouter une Nouvelle Fiche

### 1. Créer le fichier

```bash
touch 01-VEILLE/ARTICLES/veille-$(date +%Y%m%d).md
```

### 2. Format Template

```markdown
---
Source: Nom de la source
Date: YYYY-MM-DD
URL: https://...
Catégorie: Énergie & Électrification
---

# Titre de la fiche

## Résumé
Description brève (2-3 lignes)

## Impact Praestria
- ✓ Point 1
- ✓ Point 2

## Actions
1. Action 1
2. Action 2
```

### 3. Push

```bash
git add 01-VEILLE/ARTICLES/veille-*.md
git commit -m "feat: Nouvelle veille [Catégorie]"
git push origin main
```

✅ **GitHub Actions déclenche automatiquement le sync + build**

---

## 🔍 Troubleshooting

### ❌ Erreur : "build failed"

```bash
cd 03-SITE_PRAESTRIA_PROJECT

# Nettoyer cache
rm -rf .next out node_modules

# Réinstaller dépendances
npm ci

# Retenter
npm run sync:veille:build
```

### ❌ Erreur : "sync: 0 items"

```bash
# Vérifier format Markdown
cat 01-VEILLE/ARTICLES/veille-*.md

# Vérifier chemins dans sync-veille.mjs
grep "readdir" scripts/sync-veille.mjs
```

### ❌ Veille n'apparaît pas sur le site

1. Vérifier que `out/fr/veille/page.html` existe:
   ```bash
   ls -la 03-SITE_PRAESTRIA_PROJECT/out/fr/veille/
   ```

2. Vérifier `veille-feed.json` contient les items:
   ```bash
   cat 03-SITE_PRAESTRIA_PROJECT/src/data/veille-feed.json | head -50
   ```

3. Vérifier routing OVH est correct

---

## 📊 Checklist Déploiement

- [ ] Build local réussi (`npm run sync:veille:build`)
- [ ] `out/` contient les pages HTML
- [ ] Fiches visibles dans `veille-feed.json`
- [ ] Credentials OVH validés
- [ ] Fichiers uploadés via SFTP
- [ ] Route `/fr/veille/` configurée en OVH
- [ ] Test live: `https://praestria.com/fr/veille/`
- [ ] GitHub Actions workflow actif
- [ ] Slack webhook testé
- [ ] Équipe notifiée ✅

---

## 💡 Commandes Rapides

```bash
# Depuis le dossier racine "Veille Praestria"
cd "/Users/bastiengaboriau/Desktop/Veille Praestria"

# Sync uniquement
cd 03-SITE_PRAESTRIA_PROJECT && npm run sync:veille

# Sync + Build
cd 03-SITE_PRAESTRIA_PROJECT && npm run sync:veille:build

# Déployer sur OVH
cd 03-SITE_PRAESTRIA_PROJECT/out && sftp bastiengaboriau@ftp.praestria.com

# Vérifier GitHub Actions
open https://github.com/bastiengaboriau/veille-praestria/actions
```

---

## 📞 Support

- **Issues Build:** `3/errors` & GitHub Actions tab
- **Issues OVH:** OVH Control Panel → Web Hosting → praestria.com
- **Issues Slack:** Vérifier `SLACK_WEBHOOK_URL` secret


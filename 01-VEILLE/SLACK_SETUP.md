# Configuration Slack — Veille Réglementaire Praestria

## 📋 Setup Slack Webhook

### Étape 1 : Utiliser le canal existant

Le canal `#veille-praestria` existe déjà. Vérifier que Vous et Maxime y ont accès.

### Étape 2 : Créer l'application Slack

1. Aller sur https://api.slack.com/apps
2. Cliquer **"Create New App"** → **"From scratch"**
3. Remplir :
   - **App name** : `Veille Praestria Bot`
   - **Workspace** : Sélectionner workspace Praestria
4. Cliquer **"Create App"**

### Étape 3 : Activer les webhooks

1. Dans le menu gauche, cliquer **"Incoming Webhooks"**
2. Activer **"Activate Incoming Webhooks"**
3. Cliquer **"Add New Webhook to Workspace"**
4. Sélectionner le canal `#veille-reglementaire-praestria`
5. Cliquer **"Allow"**

### Étape 4 : Récupérer l'URL du w

1. Copier l'URL affichée (format : `https://hooks.slack.com/services/YOUR/WEBHOOK/URL`)
2. La coller dans `.env.production` :

```bash
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK/URL
SLACK_CHANNEL=#veille-praestria
```

### Étape 5 : Récupérer les IDs Slack (pour les mentions)

Pour les notifications urgentes :

1. Dans Slack, chercher votre profil
2. Cliquer sur votre nom → **"Profile"**
3. Cliquer **"...more"** → **"Copy user ID"**
4. Format : `U123XXXXX`

Faire la même pour Maxime.

5. Ajouter dans `.env.production` :

```bash
SLACK_MENTIONS_URGENT=U[VotreID] U[MaximeID]
SLACK_MENTIONS_NORMAL=U[VotreID]
```

## 🧪 Test du webhook

Tester manuellement avec curl :

```bash
curl -X POST -H 'Content-type: application/json' \
  --data '{
    "text":"🚨 Test de notification — Veille Praestria",
    "blocks":[
      {
        "type":"section",
        "text":{"type":"mrkdwn","text":"*Test notification* ✅"}
      }
    ]
  }' \
  $SLACK_WEBHOOK_URL
```

## 📊 Message template

Format standard des notifications :

```json
{
  "text": "🚨 [CATÉGORIE] Nouvelle actualité publiée",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*📋 Titre* : [Titre de l'actualité]\n*📅 Date* : YYYY-MM-DD\n*🏢 Source* : [Organisme]\n*⚡ Impact* : ÉLEVÉ/MOYEN/FAIBLE"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Impact Praestria*\n[Description 1-2 lignes]"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {"type": "plain_text", "text": "Voir la fiche"},
          "url": "[URL fiche]",
          "style": "primary"
        }
      ]
    },
    {
      "type": "context",
      "elements": [
        {
          "type": "mrkdwn",
          "text": "👥 @[Vous] @Maxime"
        }
      ]
    }
  ]
}
```

## 🔄 Automatisation avec GitHub Actions (optionnel)

Pour déclencher automatiquement les notifications :

1. Créer un fichier `.github/workflows/slack-notify-veille.yml`
2. Le workflow se déclenche à chaque push dans `01-VEILLE/`
3. Envoie un message Slack avec les changements détectés

Exemple :

```yaml
name: Slack Notify - Veille

on:
  push:
    paths:
      - '01-VEILLE/ARTICLES/**'
      - '01-VEILLE/REGLEMENTATIONS/**'
      - '01-VEILLE/INDEX.md'

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Send Slack notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          webhook_url: ${{ secrets.SLACK_WEBHOOK_URL }}
          fields: repo,message,commit
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

---

## ⚙️ Variables d'environnement

**À ajouter dans `.env.production`** :

```bash
# Slack Configuration
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK/URL
SLACK_CHANNEL=#veille-reglementaire-praestria
SLACK_MENTIONS_URGENT=U[ID1] U[ID2]
SLACK_MENTIONS_NORMAL=U[ID1]
SLACK_ENABLED=true
```

---

**Dernière mise à jour** : 2026-07-09

# Veille Réglementaire Praestria

Structure centralisée pour la gestion de la veille réglementaire et de la documentation Praestria.

## 📂 Structure des dossiers

```
Veille Praestria/
├── 01-VEILLE/                          # Veille réglementaire et actualités
│   ├── REGLEMENTATIONS/                # Textes réglementaires, lois, décrets
│   └── ARTICLES/                       # Articles, actualités, analyses
├── 02-DOCUMENTATION/                   # Documents et ressources
│   ├── CRM_ANTIDOX/                    # Documentation CRM Antidox
│   ├── CRM_ENERGIE/                    # Documentation CRM Énergie
│   ├── NOTES_POSITION/                 # Notes de position, livres blancs
│   └── RESSOURCES_HR/                  # Fiches de poste, RH
├── 03-SITE_PRAESTRIA_PROJECT/          # Projet Next.js du site vitrine
├── 04-ASSETS/                          # Ressources graphiques, logos
└── README.md                           # Ce fichier
```

## 🎯 Utilisation

### Veille réglementaire
- **REGLEMENTATIONS** : Stocker les textes officiels, directives européennes, lois françaises
- **ARTICLES** : Actualités, analyses, tendances du marché

### Documentation
- Organiser par domaine (CRM, Position, RH)
- Format : PDF, Word, Excel, PowerPoint

### Projet Site
- Le projet Next.js complet du site vitrine Praestria
- Structure: src/, public/, config files

### Assets
- Images, logos, icônes
- Ressources graphiques réutilisables

## 📝 Format de suivi de la veille

Pour ajouter une info de veille, créer un fichier Markdown dans le dossier approprié avec cette structure :

```markdown
# [Titre]

**Source** : [Ministère / Organisme]  
**Date** : YYYY-MM-DD  
**URL** : [lien]  
**Catégorie** : [RGPD / Énergie / Conformité / etc.]  

## Résumé
[Description de l'actualité]

## Impact Praestria
[Impacts potentiels sur Praestria]

## Actions
- [ ] Action 1
- [ ] Action 2
```

---

**Dernière mise à jour** : 2026-07-09

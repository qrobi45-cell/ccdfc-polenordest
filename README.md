# CAVT — Constat contradictoire de fin de chantier (PTNE)

Application autonome inspirée du formulaire PDF fourni par l'utilisateur.

## Contenu
- `index.html` : interface de saisie et génération PDF locale au navigateur.
- `template-page-1.jpg`, `template-page-2.jpg` : arrière-plans haute résolution issus des deux pages du formulaire source.
- `logo-cavt.png`, icônes et manifeste : identité CAVT et installation sur tablette/téléphone.
- `sw.js` : cache applicatif.
- `.assetsignore` : exclusion du dossier Git et de fichiers non destinés à être publiés.
- `_headers` : en-têtes HTTP de base.

## Fonctionnement
- Le PDF principal conserve les deux pages du formulaire fourni.
- Les champs laissés vides ne sont pas ajoutés au PDF.
- Les cases à cocher, remises en état, surfaces, revêtements, montants, observations et dates sont reportés sur le modèle.
- Deux zones de signature sont prévues : Orléans Métropole et concessionnaire.
- Les photos sont facultatives et ajoutées en annexe après les deux pages originales, car le formulaire source ne comporte pas de rubrique photo.
- La génération du PDF s'effectue localement dans le navigateur. Cette version ne transmet pas les données à un serveur ni à OneDrive.

## Déploiement Cloudflare Workers Builds
Créer un dépôt GitHub dédié et placer tous les fichiers du pack à la racine.

- Nom de projet : `cavt-fin-chantier-ptne`
- Commande de build : laisser vide
- Commande de déploiement :

```bash
npx wrangler deploy --assets ./ --name cavt-fin-chantier-ptne --compatibility-date 2026-12-01
```

Ne pas déplacer ni renommer les deux fichiers `template-page-*.jpg` : ils doivent rester à côté de `index.html`.

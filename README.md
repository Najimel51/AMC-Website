# AMC Digital — Site vitrine

Site vitrine de l'agence AMC Digital (Reims) + démos clients.

## Structure
- `index.html` — site principal
- `demo-plombier.html` — démo Plomberie Garnier
- `demo-boulangerie.html` — démo Le Pétrin de Reims
- `img/` — toutes les images (hébergées en local)

## Déploiement
Site statique, aucune dépendance, aucun build.

### Netlify (recommandé — le formulaire de contact en dépend)
1. Pousser ce dossier sur un repo GitHub
2. Sur Netlify : "Add new site" → "Import an existing project" → choisir le repo
3. Laisser les réglages par défaut (pas de build command, publish = `.`)
4. Déployer

Le `netlify.toml` configure les URLs propres et le cache.

### Vercel / autre hébergeur statique
Fonctionne aussi, MAIS le formulaire de contact (Netlify Forms) ne sera pas traité.

## À vérifier avant mise en ligne
- [ ] Lien de prise de rendez-vous Cal valide
- [ ] Renseigner un domaine personnalisé

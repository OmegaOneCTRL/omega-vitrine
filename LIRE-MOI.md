# Ωméga — vitrine Web clair

Version standard du site Ωméga, pensée pour un hébergement HTTPS classique. Le site est identique à la version .onion : 100 % statique, sans JavaScript, sans cookie, sans traqueur et sans ressource externe chargée automatiquement.

## Mise en ligne en deux minutes

1. **Netlify Drop** : ouvrir `https://app.netlify.com/drop` et déposer le dossier `site` entier. Le fichier `site/_headers` est reconnu pour appliquer les en-têtes de sécurité.
2. **Cloudflare Pages** : lors de la création du projet, choisir l’upload direct et indiquer `site` comme dossier de sortie. `_headers` est également reconnu.
3. **GitHub Pages** : déposer le contenu de `site` à la racine d’un dépôt public, branche `main`, puis activer GitHub Pages sur cette branche.
4. **Serveur perso** : servir le dossier `site` en HTTPS avec nginx, Apache ou Caddy.

Aucune étape de build, aucun runtime et aucune variable d’environnement ne sont nécessaires. Le domaine ou sous-domaine est à choisir chez l’hébergeur ; aucun domaine n’est codé en dur dans le site.

## Fichiers

- `site/index.html` : page unique.
- `site/styles.css` : feuille de style, palette et responsive.
- `site/assets/` : logo, couverture du guide et deux miniatures.
- `site/404.html`, `site/favicon.svg`, `site/robots.txt`.
- `site/_headers` : en-têtes HTTP de sécurité pour Netlify / Cloudflare Pages.
- `netlify.toml` : configuration de publication Netlify.

## Modifier

Tout le contenu est dans `site/index.html`. Les couleurs sont dans les variables CSS en tête de `site/styles.css` (`--gold`, `--gold-bright`, `--bg`, `--cream`). Les liens de soutien pointent vers Patreon et YouTube ; l’adresse de contact est `projetomegafr@proton.me`.

## Vie privée et sécurité

- Pas de JavaScript, localStorage, cookie, formulaire ou iframe.
- `referrer` envoyé : aucun. CSP restrictive via meta et en-têtes.
- Les polices sont celles du système : aucune requête vers un catalogue externe.
- Les liens Patreon et YouTube ne communiquent rien tant qu’ils ne sont pas cliqués ; ils s’ouvrent dans un nouvel onglet avec `noopener noreferrer`.

# Landing 0Flow — export statique pour LPPP_0flow

Contenu généré depuis le repo LPPP (Django) pour déploiement sur le repo **LPPP_0flow** (GitHub + GitLab + Vercel).

- **index.html** : page proposition 0flow (thème 0Flaw, hero image, rapport SEO, etc.)
- **rapport.html** : présentation + résumé SEO + analyse complète (lien depuis la landing).
- **hero-0flow.png** : image de fond du hero.
- **vercel.json** : config Vercel (page statique, pas de build).

## Régénérer l’export (depuis la racine LPPP)

```bash
python3 manage.py export_landing_static 0flow --output deploy/static-0flow-vercel/index.html --rapport-md docs/contacts/0flow/rapport-complet-0flow.md
cp apps/landing_pages/static/landing_pages/images/hero-0flow.png deploy/static-0flow-vercel/
# Puis remplacer dans index.html : /static/landing_pages/images/hero-0flow.png → hero-0flow.png
```

## Pousser vers le repo LPPP_0flow

Voir **PUSH-LPPP-0FLOW.md** (à la racine de `deploy/` ou dans `docs/contacts/0flow/`).

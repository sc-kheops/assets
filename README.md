# sc-kheops/assets

Ressources statiques publiques de SC Khéops, hébergées via GitHub Pages sur le domaine `assets.sc-kheops.com`.

## Structure
.
├── CNAME                              # Configuration custom domain GitHub Pages
├── index.html                         # Page racine (noindex)
├── signatures/                        # Logos pour signatures email
│   └── logo_signature_232x632.png     # Logo principal signature email SC
└── favicons/                          # Favicons (réservé pour usage futur)

## Convention d'URL

Chaque fichier à la racine du repo est accessible sous `https://assets.sc-kheops.com/<chemin>`.

Exemple :

- `signatures/logo_signature_232x632.png` → `https://assets.sc-kheops.com/signatures/logo_signature_232x632.png`

## Ajout d'un nouvel asset

1. Cloner le repo : `git clone git@github.com:sc-kheops/assets.git`
2. Ajouter le fichier dans le sous-dossier pertinent (créer le sous-dossier si besoin)
3. Commit + push :
```bash
   git add .
   git commit -m "Add <description>"
   git push
```
4. L'asset est disponible publiquement sous 1-2 minutes (délai de build et déploiement GitHub Pages)

## Contraintes

- **Public uniquement** : ce repo est public et tout son contenu l'est par construction. Ne pas y mettre de fichier confidentiel, sensible ou interne.
- **Pas de versionnement actif des assets** : si un asset doit évoluer (ex. nouveau logo), remplacer le fichier en place sous le même nom. Les destinataires d'email recevant des signatures qui pointent vers cet asset verront automatiquement la nouvelle version.
- **Conserver les anciens** : pour archiver une version historique d'un asset, copier l'ancien fichier sous un nom suffixé (`logo_signature_232x632_v1.png`) avant de remplacer.

## Source

Les assets canoniques sont gérés en parallèle dans `SC-KHEOPS - MODELES-TEMPLATES - BRANDING\` sur SharePoint. Le repo est une copie publiée pour usage web (signatures email, futures intégrations).
# AGO Admin Web — build public

Poste de travail du bureau et des services, publié à :

https://daviekue-png.github.io/ago-admin/

Ce dépôt ne contient aucun code source : uniquement le build Flutter Web généré
depuis le dossier source `ago_admin/`.

- Branche : `gh-pages`
- Commande de build : `flutter build web --release --no-pub --base-href /ago-admin/`
- Le site Super Admin est publié séparément à partir de la même source avec
  `--dart-define=ESPACE_SUPER_ADMIN=true` sur
  https://daviekue-png.github.io/ago-super-admin/ (dépôt
  `daviekue-png/ago-super-admin`).

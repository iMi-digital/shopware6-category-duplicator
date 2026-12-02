# CLAUDE.md

Shopware 6 plugin (`iMidiCategoryDuplicator`) that duplicates a category including its full subtree via the admin category tree context menu. Supports Shopware 6.7. See README.md for usage, configuration and known limitations.

## Key Components

- `src/Core/Framework/Api/Controller/CloneCategoryController.php` – API endpoint `POST /api/_admin/imidi-category-duplicator/clone-category/{categoryId}`; clones the category recursively.
- `src/Resources/app/administration/.../sw-category-tree-override/` – overrides `sw-category-tree` to enable "Duplicate" and call the endpoint.

## Development

Build admin JS from the Shopware root with `bin/build-administration.sh`.

Notes:
- The built admin bundle (Vite) in `src/Resources/public/administration/` is committed; rebuild it after JS/Twig changes.
- `Component.override()` will be deprecated in Shopware 6.8.

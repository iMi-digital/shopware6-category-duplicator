# Shopware 6 Category Duplicator

Shopware 6 extension to duplicate full category subtrees including all child categories.

[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/iMi-digital/shopware6-category-duplicator)

## Installation

```bash
composer require imi/shopware6-category-duplicator
bin/console plugin:refresh
bin/console plugin:install -a iMidiCategoryDuplicator
```

## Version Support

| Plugin Version | Shopware Version |
|----------------|------------------|
| 2.x | 6.4.x |
| 3.x | 6.6.x |
| 4.x | 6.7.x |

## How To Use

1. Right click on any category in the tree in the admin panel
2. Choose "Duplicate"
3. The category and all its children will be cloned

![Screenshot](/screenshot.png?raw=true "Screenshot")

## Configuration

Navigate to **Extensions > My extensions > iMidiCategoryDuplicator > Configure**:

| Setting | Description |
|---------|-------------|
| Clone product category association | Products assigned to the original category are also assigned to the cloned category |
| Clone category custom fields association | Cloned categories keep the custom fields of the original category |

## Known Limitations

- **SEO URLs** are not automatically generated for copied categories. Use `/admin#/sw/settings/cache/index` to rebuild the SEO URL indices after duplicating.
- **Category Position** may need manual adjustment after duplication.
- **" - Copy" Suffix** is hardcoded and not translatable.

For known issues, check the [issues page](https://github.com/iMi-digital/shopware6-category-duplicator/issues).

## About Us

iMi digital GmbH offers Shopware related open source modules. If you are confronted with any bugs, you may want to open an issue here.

In need of support or an implementation of a module in an existing system, feel free to contact us. In this case, we will provide full service support for a fee.

Of course we provide development of closed-source modules and full Shopware 6 shops as well.

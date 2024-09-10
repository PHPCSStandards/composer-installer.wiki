## Problem/Motivation

Composer allows declaring [the type of a package][composer-package-type]. When no 
type is declared, the default is `"library"`.

There are various [composer plugins][composer-plugin] that can install (_register_) external
standards with PHP_CodeSniffer:

- <del>https://github.com/higidi/composer-phpcodesniffer-standards-plugin</del> (marked as "abandoned" in Packagist).
- https://github.com/DealerDirect/phpcodesniffer-composer-installer
- <del>https://github.com/SimplyAdmire/ComposerPlugins</del> (marked as "abandoned" in Packagist).

For these installers to work, the package type needs to be set to `"phpcodesniffer-standard"`.

There are also [a lot of packages][phpcodesniffer-packages] that adhere to this type.

## Proposed changes

Adding the following line to the `composer.json` will make it possible for such packages to install this external PHPCS standard using Composer:

```json
    "type" : "phpcodesniffer-standard"
```

This will in _no way_ change the existing behaviour of this package for users that do not include one of the packages mentioned above in their projects `composer.json`.

[composer-package-type]: https://getcomposer.org/doc/04-schema.md#type
[composer-plugin]: https://getcomposer.org/doc/articles/plugins.md
[phpcodesniffer-packages]: https://github.com/search?q=path%3A**%2Fcomposer.json+type+phpcodesniffer-standard&type=code&ref=advsearch

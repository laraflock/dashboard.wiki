# Installation
Odot Media packages utilize [Composer](http://getcomposer.org/), for more information on how to install Composer please read the [Composer Documentation](https://getcomposer.org/doc/00-intro.md).

## Preperation
---
Open your `composer.json` file and add the following to the `require` array:

```
"odotmedia/dashboard": "1.0.*"
```

> **Note:** Make sure that after the required changes your `composer.json` file is valid running `composer validate`.

## Install the dependencies

Run Composer to install or update the new requirement.

```bash
$ composer install
```

or

```bash
$ composer update
```
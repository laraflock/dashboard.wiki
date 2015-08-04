Laraflock packages utilize [Composer](http://getcomposer.org/), for more information on how to install Composer please read the [Composer Documentation](https://getcomposer.org/doc/00-intro.md).

## Preperation
Open your `composer.json` file and add the following to the `require` array:

```json
"laraflock/dashboard": "~3.0"
```

Or you can just do the following from the command line.

```bash
composer require laraflock/dashboard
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
## Integration

After installing the package, open your Laravel config file located at `config/app.php` and add the following lines.

In the `$providers` array add the following service provider for this package.

```php
Laraflock\Dashboard\Providers\DashboardServiceProvider::class,
```

This will also register all the dependencies that this package has inside the `DashboardServiceProvider` class.

## Package Installation

### CLI Fresh Install

Run the following command to setup the database credentials, initial admin user and publish the database migrations and views/assets. This will go through the setup of your project using the Dashboard. Currently we **ONLY** support MySQL with the installer. This does not try to connect to the database, it just builds out the `.env` file located in the root of your project.

```bash
$ php artisan dashboard:install
```

> **Note:** This will run `php artisan dashboard:fresh` that will delete the default Laravel authentication routes, controllers and migrations.

### CLI Install (on existing application)

In order to set this up on an application that is already being developed, you will run the following command. This will do the package migrations, setup the default roles, and setup your first user.

```bash
$ php artisan dashboard:setup
```
> **Note:** This will run `php artisan dashboard:fresh` that will delete the default Laravel authentication routes, controllers and migrations.
During the installation process a new configuration file will be copied to your `config` directory named `odotmedia.dashboard.php`.

Here is the default settings inside this config file:

```php
<?php

return [
    /*
     * Title on pages
     */
    'title'          => 'Dashboard',
    /*
     * Credits in footer of page
     */
    'credits'        => 'Odot Media LLC',
    /*
     * Default role during user registration
     */
    'defaultRole'    => 'registered',
    /*
     * Allow registration by new users via registration form
     */
    'registration'   => false,
    /*
     * Requires user activate before activation
     */
    'activations'    => false,
    /*
     * Use the default routes
     * - true, odotmedia/dashboard takes care of the routes
     * - false, you'll take care of routing yourself
     */
    'routes'         => true,
    /*
     * Override the view namespace
     */
    'viewNamespace' => 'dashboard',
];

```

## Title

This is the default name that shows up on the dashboard itself over the side navigation.

## Credits

This is the default credits that the dashboard will have in the copyright area of the dashboard.

## Default Role

This is the default role that a user will get assigned to when doing the following:

- Signs up for an account through registration
- Admin creates a user through the dashboard itself

> __Important:__ This will fail if you do not do one of the CLI setups, please refer to the [Setup and Integration](Setup-and-Integration) documentation.

## Registration

This will activate the route of `/auth/register` and allow registration to take place for the application.

## Activations

This will activate the route of `/auth/activate` and require that new registrations and user creations from the dashboard to actually activate their account before logging in.

> __Important:__ This package does not include emails or workflow to fire events to send activation codes to the user. We will think about adding this in a future release.

## Routes

This is active by default and this means you will be registering the packages routes and controllers. This will allow you to start using this, but can also be turned off in order to setup custom workflows to your applications need.

## View Namespace

This is used to override the vendor prefix of the views. This will also override where the views get published in your application as well, or will allow other packages to easily extend the views to their needs.
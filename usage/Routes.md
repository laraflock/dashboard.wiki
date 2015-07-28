By default you can use the routes in this package. They are the following:

### Authentication

#### __\Laraflock\Dashboard\Controllers\AuthController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/login` | login |	auth.login |
| POST | `/login` | authentication |	auth.login |
| GET | `/logout` | logout	| auth.logout |
| GET | `/reset` | reset |	auth.reset |
| POST | `/reset` | resetPassword	 | auth.reset |
| GET | `/register` | register | auth.register |
| POST | `/register` | registration | auth.register |
| GET | `/activate` | activate | auth.activate |
| POST | `/activate` | activation | auth.activate |
| GET | `/unauthorized ` | unauthorized | auth. unauthorized |



### Dashboard

#### __\Laraflock\Dashboard\Controllers\DashboardController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/dashboard` | index | dashboard.index |

### Account

#### __\Laraflock\Dashboard\Controllers\AccountController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/dashboard/account` | edit | account.edit |
| POST | `/dashboard/account/{id}` | update | account.update |

### Users

#### __\Laraflock\Dashboard\Controllers\UsersController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/users` | index | users.index |
| POST | `/users` | store | users.index |
| GET | `/users/create` | create | users.create |
| GET | `/users/{id}/edit` | edit | users.edit |
| POST | `/users/{id}/edit` | update | users.edit |
| DELETE | `/users/{id}/delete` | delete | users.delete |

### Roles

#### __\Laraflock\Dashboard\Controllers\RolesController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/roles` | index | roles.index |
| POST | `/roles` | store | roles.index |
| GET | `/roles/create` | create | roles.create |
| GET | `/roles/{id}/edit` | edit | roles.edit |
| POST | `/roles/{id}/edit` | update | roles.edit |
| DELETE | `/roles/{id}/delete` | delete | roles.delete |

### Permissions

#### __\Laraflock\Dashboard\Controllers\PermissionsController__

| Verb | Path | Action | Route Alias |
|---|---|---|---|
| GET | `/permissions` | index | permissions.index |
| POST | `/permissions` | store | permissions.index |
| GET | `/permissions/create` | create | permissions.create |
| GET | `/permissions/{id}/edit` | edit | permissions.edit |
| POST | `/permissions/{id}/edit` | update | permissions.edit |
| DELETE | `/permissions/{id}/delete` | delete | permissions.delete |

## Using your own Routes?

If you are using your own routes and controllers, I would copy and paste the routes file over to your `app/Http/routes.php` file, and edit from there. You'll need to make some edits to your `app\Providers\RouteServiceProvider.php` on line 17.

__Change:__ `protected $namespace = 'App\Http\Controllers';`

__To:__ `protected $namespace = '';`

This will let you use Controllers from anywhere inside your `app/Http/routes.php` file, so you'll need to put the full namespace in for your controllers going forward.
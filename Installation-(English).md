# Pre-installation steps

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the **Resource-Files** folder to your **pterodactyl** folder (_according to the name you have given it_).

# Code installation

1. In `app/Http/Controllers/Api/Client/ClientController.php` below :
```php
use Pterodactyl\Http\Requests\Api\Client\GetServersRequest;
```
add :
```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
```
and below :
```php
public function permissions()
    {
        return [
            'object' => 'system_permissions',
            'attributes' => [
                'permissions' => Permission::permissions(),
            ],
        ];
    }
```
**add the code contained in the file `API-Calls.php`**

2. In `app/Models/Permission.php` below :
```php
'file' => [
    'description' => 'Permissions that control a user\'s ability to modify the filesystem for this server.',
    'keys' => [
        'create' => 'Allows a user to create additional files and folders via the Panel or direct upload.',
        'read' => 'Allows a user to view the contents of a directory, but not view the contents of or download files.',
        'read-content' => 'Allows a user to view the contents of a given file. This will also allow the user to download files.',
        'update' => 'Allows a user to update the contents of an existing file or directory.',
        'delete' => 'Allows a user to delete files or directories.',
        'archive' => 'Allows a user to archive the contents of a directory as well as decompress existing archives on the system.',
        'sftp' => 'Allows a user to connect to SFTP and manage server files using the other assigned file permissions.',
    ],
],
```
add : 
```php
'workshop-generator' => [
    'description' => 'Permissions that control a user\'s ability to use the Workshop Generator. FILE CATEGORY PERMISSIONS REQUIRED!',
    'keys' => [
        'use' => 'Allows a user to view the Workshop Generator tab and use the tool.',
    ],
],
```

3. In `routes/api-client.php` below :
```php
Route::get('/permissions', 'ClientController@permissions');
```

add :
```php
Route::post('/steamCollection/{collectionID}', 'ClientController@steamCollection');
Route::post('/steamCollectionItem', 'ClientController@steamCollectionItem');
```

4. In `resources/scripts/routers/ServerRouter.tsx` below :
```js
import ServerErrorSvg from '@/assets/images/server_error.svg';
```
add :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```
then, below :
```js
<Can action={['settings.*', 'file.sftp']} matchAny>
    <NavLink to={`${match.url}/settings`}>Settings</NavLink>
</Can>
```
add :
```js
<Can action={'workshop-generator.*'} matchAny>
    <NavLink to={`${match.url}/workshop`}>Workshop Generator</NavLink>
</Can>
```
and finally, below :
```js
<Route path={`${match.path}/network`} exact>
    <RequireServerPermission permissions={'allocation.*'}>
        <NetworkContainer />
    </RequireServerPermission>
</Route>
```

add :
```js
<Route path={`${match.path}/workshop`} exact>
    <RequireServerPermission permissions={'workshop-generator.*'}>
        <WorkshopContainer />
    </RequireServerPermission>
</Route>
```


# Post-installation steps
## Installing dependencies
The following commands will install the necessary dependencies for building the Panel assets.

1. NodeJS 14 is required before installing the package manager.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Install the package manager and its packages.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Compile for production
The following command will compile the Panel with your changes.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```
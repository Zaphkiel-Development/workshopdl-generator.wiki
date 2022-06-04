# Pre-installation steps

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the **Resource-Files** folder to your **pterodactyl** folder (_according to the name you have given it_).

# Installing the code

1. In `/app/Transformers/Api/Client/ServerTransformer.php` under `'node' => $server->node->name,` add:
```php
'egg_id' => $server->egg_id, 
```
2. In `resources/scripts/api/server/getServer.ts` under `node: string;` add: 
```js
eggId: number;
```
3. In the same file, under `node: data.node,` add:
```js
eggId: data.egg_id,
```

4. In `app/Http/Controllers/Api/Client/ClientController.php` under :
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
then, under :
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
Add the code contained in the file `API-Calls.php`

5. In `app/Models/Permission.php` below :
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
## Pterodactyl 1.7.X and under
6. In `routes/api-client.php` under :
```php
Route::get('/permissions', 'ClientController@permissions');
```

add :
```php
Route::post('/steamCollection/{collectionID}', 'ClientController@steamCollection');
Route::post('/steamCollectionItem', 'ClientController@steamCollectionItem');
```

then, under :
```php
Route::post('/power', 'Servers\PowerController@index');
```

add :
```php
Route::put('/unturnedUpdate', 'Servers\CollectionController@unturnedUpdateCollection');
```

## Pterodactyl 1.8.X and higher
6. In `routes/api-client.php` under :
```php
Route::get('/permissions', [Client\ClientController::class, 'permissions']);
```

add :
```php
Route::post('/steamCollection/{collectionID}', [Client\ClientController::class, 'steamCollection']);
Route::post('/steamCollectionItem', [Client\ClientController::class, 'steamCollectionItem']);
```

then, under :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```

add :
```php
Route::put('/unturnedUpdate', [Client\Servers\CollectionController::class, 'unturnedUpdateCollection']);
```


7. In `resources/scripts/routers/ServerRouter.tsx` under :
```js
import ServerErrorSvg from '@/assets/images/server_error.svg';
```
add :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```

then, under :
```js
const clearServerState = ServerContext.useStoreActions(actions => actions.clearServerState);
```

add :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)

// DON'T FORGET TO EDIT THESE VALUES !
var authorizedEggs = [15, 9]
```
**Remember to modify these values with Garry's Mod and Unturned EggIDs**.

then, under :
```js
<Can action={['settings.*', 'file.sftp']} matchAny>
    <NavLink to={`${match.url}/settings`}>Settings</NavLink>
</Can>
```
add :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Can action={'workshop-generator.*'} matchAny>
        <NavLink to={`${match.url}/workshop`}>Workshop Generator</NavLink>
    </Can>
}
```
to finish, under :
```js
<Route path={`${match.path}/network`} exact>
    <RequireServerPermission permissions={'allocation.*'}>
        <NetworkContainer />
    </RequireServerPermission>
</Route>
```

add :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Route path={`${match.path}/workshop`} exact>
        <RequireServerPermission permissions={'workshop-generator.*'}>
            <WorkshopContainer />
        </RequireServerPermission>
    </Route>
}
```

8. In the file `resources/scripts/components/server/workshop/WorkshopContainer.tsx` change the values :
```js
var garrysmodEgg = [9]
var unturnedEgg = [15]
```
by your Garry's Mod and Unturned EggID(s)

# Post-installation steps
## Install dependencies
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
# Étapes de pré-installation

Avant de commencer l'installation, ajoutez la configuration eslint à votre pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Une fois que vous avez fait cela, vous devez mettre en ligne le contenu du dossier **Resource-Files** vers votre dossier **pterodactyl** (_selon le nom que vous lui avez donné_).

# Installation du code

1. Dans `/app/Transformers/Api/Client/ServerTransformer.php` sous `'node' => $server->node->name,` ajoutez:
```php
'egg_id' => $server->egg_id, 
```
2. Dans `resources/scripts/api/server/getServer.ts` sous `node: string;` ajoutez: 
```js
eggId: number;
```
3. Dans le même fichier, sous `node: data.node,` ajoutez:
```js
eggId: data.egg_id,
```

4. Dans `app/Http/Controllers/Api/Client/ClientController.php` sous :
```php
use Pterodactyl\Http\Requests\Api\Client\GetServersRequest;
```
ajoutez :
```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
```
ensuite, sous :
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
ajoutez le code contenu dans le fichier `API-Calls.php`

5. Dans `app/Models/Permission.php` en dessous de :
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
ajoutez : 
```php
'workshop-generator' => [
    'description' => 'Permissions that control a user\'s ability to use the Workshop Generator. FILE CATEGORY PERMISSIONS REQUIRED!',
    'keys' => [
        'use' => 'Allows a user to view the Workshop Generator tab and use the tool.',
    ],
],
```

## Pterodactyl 1.7.X et inférieur
6. Dans `routes/api-client.php` sous :
```php
Route::get('/permissions', 'ClientController@permissions');
```

ajoutez :
```php
Route::post('/steamCollection/{collectionID}', 'ClientController@steamCollection');
Route::post('/steamCollectionItem', 'ClientController@steamCollectionItem');
```

ensuite, sous:
```php
Route::post('/power', 'Servers\PowerController@index');
```

ajoutez :
```php
Route::put('/unturnedUpdate', 'Servers\CollectionController@unturnedUpdateCollection');
```

## Pterodactyl 1.8.X et supérieur
6. Dans `routes/api-client.php` sous :
```php
Route::get('/permissions', [Client\ClientController::class, 'permissions']);
```

ajoutez :
```php
Route::post('/steamCollection/{collectionID}', [Client\ClientController::class, 'steamCollection']);
Route::post('/steamCollectionItem', [Client\ClientController::class, 'steamCollectionItem']);
```

ensuite, sous :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```

ajoutez :
```php
Route::put('/unturnedUpdate', [Client\Servers\CollectionController::class, 'unturnedUpdateCollection']);
```


7. Dans `resources/scripts/routers/ServerRouter.tsx` sous :
```js
import ServerErrorSvg from '@/assets/images/server_error.svg';
```
ajoutez :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```

ensuite, sous :
```js
const clearServerState = ServerContext.useStoreActions(actions => actions.clearServerState);
```

ajoutez :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)

// DON'T FORGET TO EDIT THESE VALUES !
var authorizedEggs = [15, 9]
```
**Pensez à modifier ces valeurs par les EggID de Garry's Mod et Unturned**

ensuite, sous :
```js
<Can action={['settings.*', 'file.sftp']} matchAny>
    <NavLink to={`${match.url}/settings`}>Settings</NavLink>
</Can>
```
ajoutez :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Can action={'workshop-generator.*'} matchAny>
        <NavLink to={`${match.url}/workshop`}>Workshop Generator</NavLink>
    </Can>
}
```
pour finir, sous :
```js
<Route path={`${match.path}/network`} exact>
    <RequireServerPermission permissions={'allocation.*'}>
        <NetworkContainer />
    </RequireServerPermission>
</Route>
```

ajoutez :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Route path={`${match.path}/workshop`} exact>
        <RequireServerPermission permissions={'workshop-generator.*'}>
            <WorkshopContainer />
        </RequireServerPermission>
    </Route>
}
```

8. Dans le fichier `resources/scripts/components/server/workshop/WorkshopContainer.tsx` modifiez les valeurs
```js
var garrysmodEgg = [9]
var unturnedEgg = [15]
```
par vos EggID Garry's Mod ainsi que Unturned

# Étapes de la post-installation
## Installer les dépendances
Les commandes suivantes installeront les dépendances nécessaires pour construire les actifs du Panel.

1. NodeJS 14 est nécessaire avant d'installer le gestionnaire de paquets.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Installez le gestionnaire de paquets et ses paquets.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Compiler pour la production
La commande suivante compilera le Panel avec vos changements.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```
**⚠️ Внимание: Из-за нехватки времени я больше не могу предоставлять регулярные обновления или техническую поддержку для моих аддонов. Они остаются доступны для покупки, но имейте в виду, что они предоставляются как есть, без гарантии будущей совместимости или технической поддержки. Спасибо за понимание.**

# OUTDATED

# Действия перед установкой

Перед началом установки добавьте конфигурацию eslint в свой птеродактиль.

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

После того, как вы это сделаете, вам необходимо загрузить содержимое папки **Resource-Files** в вашу папку **pterodactyl** (_в соответствии с именем, которое вы ей дали_).

# Установка кода

1. В `/app/Transformers/Api/Client/ServerTransformer.php` под `'node' => $server->node->name,` добавить:
```php
'egg_id' => $server->egg_id, 
```
2. В `resources/scripts/api/server/getServer.ts` под `node: string;` добавить: 
```js
eggId: number;
```
3. В том же файле под `node: data.node,` добавить:
```js
eggId: data.egg_id,
```

4. В `app/Http/Controllers/Api/Client/ClientController.php` под :
```php
use Pterodactyl\Http\Requests\Api\Client\GetServersRequest;
```
добавить :
```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
```
затем, под :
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
Добавьте код, содержащийся в файле `API-Calls.php`

5. В `app/Models/Permission.php` под:
```php
'file' => [
    'description' => 'Разрешения, которые контролируют возможность пользователя изменять файловую систему для этого сервера.',
    'keys' => [
        'create' => 'Позволяет пользователю создавать дополнительные файлы и папки через панель или прямую загрузку.',
        'read' => 'Позволяет пользователю просматривать содержимое каталога, но не просматривать содержимое или загружать файлы.',
        'read-content' => 'Позволяет пользователю просматривать содержимое данного файла. Это также позволит пользователю загружать файлы.',
        'update' => 'Позволяет пользователю обновлять содержимое существующего файла или каталога.',
        'delete' => 'Позволяет пользователю удалять файлы или каталоги.',
        'archive' => 'Позволяет пользователю архивировать содержимое каталога, а также распаковывать существующие архивы в системе.',
        'sftp' => 'Позволяет пользователю подключаться к SFTP и управлять файлами сервера, используя другие назначенные права доступа к файлам.',
    ],
],
```
добавить : 
```php
'workshop-generator' => [
    'description' => 'Permissions that control a user\'s ability to use the Workshop Generator. FILE CATEGORY PERMISSIONS REQUIRED!',
    'keys' => [
        'use' => 'Allows a user to view the Workshop Generator tab and use the tool.',
    ],
],
```
## Pterodactyl 1.7.X и под
6. В `routes/api-client.php` под :
```php
Route::get('/permissions', 'ClientController@permissions');
```

добавить :
```php
Route::post('/steamCollection/{collectionID}', 'ClientController@steamCollection');
Route::post('/steamCollectionItem', 'ClientController@steamCollectionItem');
```

затем, под :
```php
Route::post('/power', 'Servers\PowerController@index');
```

добавить :
```php
Route::put('/unturnedUpdate', 'Servers\CollectionController@unturnedUpdateCollection');
```

## Pterodactyl 1.8.X и выше
6. В `routes/api-client.php` под :
```php
Route::get('/permissions', [Client\ClientController::class, 'permissions']);
```

добавить :
```php
Route::post('/steamCollection/{collectionID}', [Client\ClientController::class, 'steamCollection']);
Route::post('/steamCollectionItem', [Client\ClientController::class, 'steamCollectionItem']);
```

затем, под :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```

добавить :
```php
Route::put('/unturnedUpdate', [Client\Servers\CollectionController::class, 'unturnedUpdateCollection']);
```


7. В`resources/scripts/routers/ServerRouter.tsx` под :
```js
import ServerErrorSvg from '@/assets/images/server_error.svg';
```
добавить :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```

затем, под :
```js
const clearServerState = ServerContext.useStoreActions(actions => actions.clearServerState);
```

добавить :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)

// DON'T FORGET TO EDIT THESE VALUES !
var authorizedEggs = [15, 9]
```
**Не забудьте изменить эти значения с помощью Garry's Mod и Unturned EggID**.

затем, под :
```js
<Can action={['settings.*', 'file.sftp']} matchAny>
    <NavLink to={`${match.url}/settings`}>Settings</NavLink>
</Can>
```
добавить :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Can action={'workshop-generator.*'} matchAny>
        <NavLink to={`${match.url}/workshop`}>Workshop Generator</NavLink>
    </Can>
}
```
чтобы закончить, под :
```js
<Route path={`${match.path}/network`} exact>
    <RequireServerPermission permissions={'allocation.*'}>
        <NetworkContainer />
    </RequireServerPermission>
</Route>
```

добавить :
```js
{eggId && authorizedEggs.includes(eggId) &&
    <Route path={`${match.path}/workshop`} exact>
        <RequireServerPermission permissions={'workshop-generator.*'}>
            <WorkshopContainer />
        </RequireServerPermission>
    </Route>
}
```

8. В файле `resources/scripts/components/server/workshop/WorkshopContainer.tsx` изменить значения :
```js
var garrysmodEgg = [9]
var unturnedEgg = [15]
```
by your Garry's Mod and Unturned EggID(s)

# Действия после установки
## Установить зависимости
Следующие команды установят необходимые зависимости для создания ресурсов Панели.

1. NodeJS 14 требуется перед установкой менеджера пакетов..
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Установите менеджер пакетов и его пакеты.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Компиляция
Следующие команды скомпилирует Панель с вашими изменениями.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```

Спасибо `_Denis_#3966` за перевод.
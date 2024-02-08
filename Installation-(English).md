**⚠️  Attention: Due to time constraints, I am no longer able to provide regular updates or technical support for my addons. They remain available for purchase, but please be aware that they are provided as-is, with no guarantee of future compatibility or technical assistance. Thank you for your understanding.**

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

4. In `app/Models/Permission.php` below :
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

5. In `routes/api-client.php` under :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```

add :
```php
Route::post('/steamCollection', [Client\Servers\CollectionController::class, 'steamCollection']);
Route::post('/steamCollectionItem', [Client\Servers\CollectionController::class, 'steamCollectionItem']);
Route::put('/unturnedUpdate', [Client\Servers\CollectionController::class, 'unturnedUpdateCollection']);
```


6. In `resources/scripts/routers/routes.ts` under :
```js
import ServerActivityLogContainer from '@/components/server/ServerActivityLogContainer';
```
add :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```

then, under :
```js
{
  path: '/settings',
  permission: ['settings.*', 'file.sftp'],
  name: 'Settings',
  component: SettingsContainer,
},
```

add :
```js
{
  path: '/workshop',
  permission: 'workshop-generator.*',
  name: 'Workshop Generator',
  component: WorkshopContainer,
  eggid: [15, 9],
},
```
**Remember to modify these values with Garry's Mod and Unturned EggIDs**.

7. In the file `resources/scripts/components/server/workshop/WorkshopContainer.tsx` change the values :
```js
var garrysmodEgg = [9]
var unturnedEgg = [15]
```
by your Garry's Mod and Unturned EggID(s)

# Post-installation steps
## Install dependencies
The following commands will install the necessary dependencies for building the Panel assets.

8. NodeJS 16 is required before installing the package manager.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
9. Install the package manager and its packages.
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
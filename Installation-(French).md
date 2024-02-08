**⚠️ Attention: En raison de contraintes de temps, je ne suis plus en mesure d'assurer la mise à jour régulière ni le support technique pour mes addons. Ils restent disponibles à la vente, mais sachez qu'ils sont fournis en l'état, sans garantie de compatibilité future ou d'assistance technique. Merci de votre compréhension.**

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

4. Dans `app/Models/Permission.php` en dessous de :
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

5. Dans `routes/api-client.php` sous :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```

ajoutez :
```php
Route::post('/steamCollection', [Client\Servers\CollectionController::class, 'steamCollection']);
Route::post('/steamCollectionItem', [Client\Servers\CollectionController::class, 'steamCollectionItem']);
Route::put('/unturnedUpdate', [Client\Servers\CollectionController::class, 'unturnedUpdateCollection']);
```


6. Dans `resources/scripts/routers/routes.ts` sous :
```js
import ServerActivityLogContainer from '@/components/server/ServerActivityLogContainer';
```
ajoutez :
```js
import WorkshopContainer from '@/components/server/workshop/WorkshopContainer'
```

ensuite, sous :
```js
{
  path: '/settings',
  permission: ['settings.*', 'file.sftp'],
  name: 'Settings',
  component: SettingsContainer,
},
```

ajoutez :
```js
{
  path: '/workshop',
  permission: 'workshop-generator.*',
  name: 'Workshop Generator',
  component: WorkshopContainer,
  eggid: [15, 9],
},
```
**N'oubliez pas de modifier ces valeurs avec les EggIDs de Garry's Mod et Unturned.**.

7. Dans le fichier `resources/scripts/components/server/workshop/WorkshopContainer.tsx` modifiez les valeurs
```js
var garrysmodEgg = [9]
var unturnedEgg = [15]
```
par vos EggID Garry's Mod ainsi que Unturned

# Étapes de la post-installation
## Installer les dépendances
Les commandes suivantes installeront les dépendances nécessaires pour construire les actifs du Panel.

8. NodeJS 16 est requis avant d'installer le gestionnaire de paquets.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
9. Installez le gestionnaire de paquets et ses paquets.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Compilation pour la production
La commande suivante compilera le Panel avec vos changements.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```
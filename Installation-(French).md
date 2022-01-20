# Étapes de pré-installation

Avant de commencer l'installation, ajoutez la configuration eslint à votre pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Une fois que vous avez fait cela, vous devez mettre en ligne le contenu du dossier **Resource-Files** vers votre dossier **pterodactyl** (_selon le nom que vous lui avez donné_).

# Installation du code

1. Dans `app/Http/Controllers/Api/Client/ClientController.php` sous :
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
```
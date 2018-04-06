Étapes pour installer lumen et démarrer le projet

1) Installer **[composer](https://getcomposer.org/download/)**
2) Faire un dossier LOFTI sur votre PC et y aller
3) Clone le repo dedans `git clone git@github.com:codimac/loftiAPI.git`
4) Aller dans le répertoire et installer les packages : `composer install`
5) Créer une base de données `imacboard` sur phpmyadmin en interclassement utf8_general_ci
6) copier le fichier `.env.example` et le coller en le renommant `.env`
7) Le fichier doit ressembler à ça :
```
APP_ENV=local
APP_DEBUG=true
APP_KEY=
APP_TIMEZONE=UTC

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=imacboard
DB_USERNAME=USRENAME_PHPMYADMIN
DB_PASSWORD=PASSWORD_PHPMYADMIN

CACHE_DRIVER=file
QUEUE_DRIVER=sync
```
8) Lancer la commande `php artisan key:generate`
9) Lancer la commande `php artisan jwt:secret`
10) Lancer la commande `composer dump-autoload`
11) Faire les migrations (création des tables dans la bdd) avec la commande `php artisan migrate`
12) Lancer les seeders (Remplissage des tables) avec la commande `php artisan db:seed`
13) Pour démarrer le serveur, **toujours** taper cette commande : `php -S localhost:8080 -t public/`

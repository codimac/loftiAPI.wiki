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
APP_KEY=base64:DEHsOQLy5dSv87p7H8BVuS1FUt8VEri5xv2kastfM7k=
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
8) Pour démarrer le serveur, **toujours** taper cette commande : `php -S localhost:8080 -t public/`
9) Si vous avez bien configuré, vous avez accès à la base de données.
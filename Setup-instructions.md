Base requirements:

* PHP >=7.1
* MariaDB >=10.2, MySQL 5.7
* php.ini : upload_max_filesize = 16M
* memcached / redis

Install dependencies:

```
composer install
```

Setup the configuration file:

```
cp .env.example .env
```

Configure the database by editing `.env`

Don't forget to configure the email driver. You can set `MAIL_DRIVER=log` during development.

Run setup and database migrations:

```
php artisan key:generate
php artisan migrate
```

Start:

```
php artisan serve
```

Visit the development site:

http://localhost:8080

You can now register a user.
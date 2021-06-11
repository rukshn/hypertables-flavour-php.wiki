## Error in running Laravel migration

### No application encryption key has been specified.

**Your app key is missing**. If you get the following error, don't worry that's because you haven't set an App key. You can specify an App key by providing a hard to guess text as your App key on .env file.

The recommended way is to run the following command on your terminal

```bash
  php artisan key:generate.
```

or simply click the **Generate App Key** button on the error page, and in both ways Laravel will generate a strong App key for you.

### Make sure you can create a table called hypertables in your database

You need to have a table called `hypertables` in your database for HyperTables to function. This table will be created by running a migration in Laravel. This will automatically create a table called `hypertables` in your database.

Please make sure you do not have a table called `hypertables` in your database. If you already created a table called `hypertables` this will throw and error and migration will fail.

### Laravel Migration Error: Syntax error or access violation: 1071 Specified key was too long; max key length is 767 bytes

This is an issue that I have come across while running migrations on some servers and shared hosting providers. You can simply fix this error by changing the default database engine used by Laravel.

* Open `/config/database.php` file in the Laravel project or HyperTables Flavor PHP
* Change the database engine to 'InnoDb'

```
'mysql' => [
    ...,
    ...,
    'engine' => 'InnoDB',
 ]
```

* Save and run `php artisan migrate` command again.

### Running HyperTables Flavour PHP on a remote host instead of running it locally

If you want to run HyperTable Flavour PHP on a remote host instead of your local host, rename the `htaccess_example` file to `.htaccess` and you will be able to access the remote server by using the URL or remote IP address.

### Install dependencies without Composer installed globally

If you are someone like me who doesn't like to install composer globally, then you can simply install composer on your local project folder and install the dependencies from there.

* First download composer to your local folder following the instructions listed here - https://getcomposer.org/download/
* Instead of running `composer install` run `php composer.phar install` and your Laravel dependencies will be installed on your local project folder.
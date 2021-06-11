## Error in running Laravel migration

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
Hi there,

There are a few recommendations and requirements to use Screenshot CMS, you can read them here below.

### Requirements
- SSH Access
- A Webserver (I Recommend NGINX)
- A MySQL database
- Some disk space to store the screenshots
- Composer
- PHP 7.1
- The following PHP extensions:
```
OpenSSL PHP Extension
PDO PHP Extension
Mbstring PHP Extension
Tokenizer PHP Extension
XML PHP Extension
Ctype PHP Extension
JSON PHP Extension
```

<br />

We highly recommend it to run Screenshot CMS on a VPS with 512MB RAM or more with SSH Access.

Ok, lets continue to the installation now.

***

1. Clone the repo in a directory and configure your webserver. If you want to know which config to use for your webserver please look [here](https://github.com/siemen6/Screenshot-CMS/wiki/Configs).

2. Run `composer install --optimize-autoloader`

3. Now we have to set the right permissions. Run the following commands:
```
sudo chown -R :www-data /var/www/Screenshot-CMs
sudo chmod -R 775 /var/www/Screenshot-CMS/storage
sudo chmod -R 775 /var/www/Screenshot-CMS/bootstrap/cache
```

4. Once you've do that copy and rename the .env.example file to .env with `cp .env.example .env`

5. Run php artisan key:generate

6. Edit .env, configure the database variables and set the application URL variable.

7. If you want to optimize your application please run the following commands:
```
php artisan config:cache
php artisan route:cache
```
Note: It's not necessary to run these commands, if you don't care about optimization skip this skep.

8. Now we have to create a symlink from the storage folder to the public folder. Just run `php artisan storage:link`

9. After that run `php artisan migrate`

10. Now run `php artisan setup:run`

11. Please login, the login page is located at the environment url/login.

12. Navigate to the settings page and copy the key.

13. You're almost finished now, you only have to configure ShareX. I've created an importable config file on the configs page. Import that one and edit the key variable to the you've copied in the last step. Once you do that you're ready to make screenshots.

Happy screenshotting.
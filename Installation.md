Hi there,

There are a few recommendations and requirements to use Screenshot CMS, you can read them here below.

### Requirements
- SSH Access
- A Webserver (I Recommend NGINX)
- A MySQL database
- Some disk space to store the screenshots
- Composer
- PHP 7.1

We highly recommend it to run Screenshot CMS on a VPS with 512MB RAM or more with SSH Access.

Ok, lets continue to the installation now.

***

1. Clone the repo in a directory and configure your webserver. If you want to know which config to use for your webserver please look [here](https://github.com/siemen6/Screenshot-CMS/wiki/Configs).

2. Run `composer install --optimize-autoloader`

3. Copy and rename the .env.example file to .env with `cp .env.example .env`

4. Run php artisan key:generate

5. Edit .env, configure the database variables and set the application URL variable.

6. If you want to optimize your application please run the following commands:
```
php artisan config:cache
php artisan route:cache
```
Note: It's not necessary to run these commands, if you don't care about optimization skip this skep.

7. After that run `php artisan migrate`

8. Now run `php artisan setup:run`

9. Please login, the login page is located at the environment url/login.

10. Navigate to the settings page and copy the key.

9. You're almost finished now, you only have to configure ShareX. I've created an importable config file on the configs page. Import that one and edit the key variable to the you've copied in the last step. Once you do that you're ready to make screenshots.

Happy screenshotting.
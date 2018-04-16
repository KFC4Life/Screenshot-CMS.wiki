Hi there,

There are a few recommendations and requirements to use Screenshot CMS, you can read them here below.

### Requirements
- SSH Access
- Apache2/NGINX Webserver
- A MySQL database
- Some disk space to store the screenshots
- Composer
- PHP 7.1

We highly recommend it to run Screenshot CMS on a VPS with 512MB RAM or more with SSH Access.

Ok, lets continue to the installation now.

***

1. Clone the repo in a directory and configure your webserver. If you want to know which config to use for your webserver please look [here](https://github.com/siemen6/Screenshot-CMS/wiki/Configs).

2. Run `composer install`

3. Copy and rename the .env.example file to .env with `cp .env.example .env`

4. Run php artisan key:generate

5. Edit .env, configure the database variables and set the application URL variable.

6. After that run `php artisan migrate`

7. Now run `php artisan setup:run`

8. You're almost finished, you only have to configure ShareX, you can import the config here below:

```
{
  "Name": "Screenshot CMS",
  "DestinationType": "ImageUploader",
  "RequestURL": "https://i.example.com/screenshots/upload",
  "FileFormName": "file",
  "Arguments": {
    "key": "88A4FVQG5UqzGwJyptEb",
    "file": "%guid"
  },
  "URL": "$json:screenshot.url$"
}
```


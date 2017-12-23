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

1. Clone the repo in a directory and configure your webserver.

2. Run `composer install`

3. Copy the .env.example file to .env with `cp .env.example .env`

4. Run php artisan key:generate

5. Edit .env, configure the database variables and set the application URL variable.

6. After that run `php artisan migrate`

7. Now run `php artisan setup:run`

8. You're almost finished, you only have to configure ShareX, you can import the config here below:

```
{
  "Name": "Screenshot CMS",
  "DestinationType": "ImageUploader",
  "RequestType": "POST",
  "RequestURL": "http://i.example.com/screenshots/upload",
  "FileFormName": "file",
  "Arguments": {
    "key": "your-key",
    "file": "%guid"
  },
  "ResponseType": "Text",
  "URL": "$json:screenshot.url$"
}
```


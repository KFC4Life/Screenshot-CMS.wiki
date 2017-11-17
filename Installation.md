Hi there,

There are a few recommendations and requirements to use Screenshot CMS, you can read them here below.

### Requirements
- SSH Access
- Apache2/NGINX Webserver
- A MySQL database
- Some space to store the screenshots
- Composer
- PHP 7.1

We highly recommend it to run Screenshot CMS on a VPS with 512MB RAM or more with SSH Access.

Ok, lets continue to the installation now.

***

1. Place the files into the right directory and configure your webserver. If you're using Apache2 or NGINX, please use this config.

2. After that we have to run a few commands, they are as follows:
`cp .env.example .env`
`php artisan key:generate`

3. After that you're ready to install the application, run `php artisan install`. Now you're getting a few questions and you have to answer them.

4. You're almost ready, we only have to configure ShareX on your computer. Try to import the ShareX config thats located on [this](https://github.com/siemen6/Screenshot-CMS/wiki/configs) page.


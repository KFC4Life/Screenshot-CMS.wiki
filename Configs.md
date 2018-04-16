# Webservers

* NGINX
```
server {
        listen 80;
        listen [::]:80;

        server_name i.example.com www.i.example.com;

        root /var/www/Screenshot-CMS/public;

        index index.php .png .jpg .gif;

        error_log /var/www/Screenshot-CMS/nginx/error.log;

        access_log /var/www/Screenshot-CMS/nginx/access.log;

        location / {
            try_files $uri $uri/ /index.php?$query_string;
        }

        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/run/php/php7.1-fpm.sock;
        }

        location ~ /\.ht {
                deny all;
        }
}
```

* Apache
```
Soon
```

* Caddy
```
Soon
```

# ShareX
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
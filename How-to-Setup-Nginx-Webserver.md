# How to Setup Nginx Webserver

[Nginx](http://wiki.nginx.org/Main) is a free, open-source, high-performance and extremely fast HTTP server. To get it works with your Panada project, you can use the following sample server config:

```
server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        # this is the root of your project
        root /var/www/public;
        index index.php;

        location / {
                try_files $uri /index.php$request_uri;
        }

        location ~ \.php(.*)$ {
                fastcgi_pass unix:/var/run/php5-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
        }

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        location ~ /\.ht {
                deny all;
        }
}
```

Last, you should have `cgi.fix_pathinfo = 1;` in your php.ini
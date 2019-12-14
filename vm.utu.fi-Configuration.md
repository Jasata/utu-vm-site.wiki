*This page attempts to collect all configuration items as they have been implemented.*<br />
* Ubuntu 18.04.3 LTS (Bionic Beaver)
* Python 3.6.8

## GitHub Deploy Keys

If necessary, generate keys: `ssh-keygen -t rsa -b 4096`.

Repository owner needs to add the RSA key from vm.utu.fi user (who will deploy new versions), as a Deploy Key to the repository. Once done, clone **could** work as:

    git clone git@github.com:Jasata/utu-vm-site.git /var/www/vm.utu.fi/

But it won't, not until ACL access is grated to the user (see at the end of this page).

## PHP 7.2

For this version of Ubuntu, repository offers PHP version 7.2 (Debian 10 has 7.3). Supposedly both work just as fine for what we need it for - which is to run [*phpLiteAdmin*](https://www.phpliteadmin.org/download/). For this we need packages:

    apt install php7.2 php7.2-fpm php7.2-sqlite3 php7.2-mbstring

## Virtual Host

Two FQDNs point to the server; ftdev.utu.fi and vm.utu.fi. ftdev site appears to be configured in the `/etc/nginx/sites-available/downloads`.

Site configuration file for vm.utu.fi was added:<br />
`/etc/nginx/sites-available/vm.utu.fi`:
```nginx
ssl_certificate /etc/ssl/certs/ftdev_utu_fi_bundle.pem;
ssl_certificate_key /etc/ssl/private/ftdev.utu.fi-rsa.key;
#gzip off;

server {
    listen 80;
    listen [::]:80;
    listen 443 ssl;
    listen [::]:443;

    error_log /var/log/nginx/vm.utu.fi.error.log warn;
    access_log /var/log/nginx/vm.utu.fi.access.log;

    root /var/www/vm.utu.fi;
    server_name vm.utu.fi;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
    location /sqlite/ {
        #return 200 "location sqlite";
        alias /usr/share/phpliteadmin/;
        index /sqlite/phpliteadmin.php;
        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_pass unix:/run/php/php7.2-fpm.sock;
            # It is recommended to use $request_filename with alias
            fastcgi_param SCRIPT_FILENAME $request_filename;
            #fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
    #location / {
    #    include uwsgi_params;
    #    uwsgi_pass unix:/run/uwsgi/vm.utu.fi.socket;
    #}
}
```
**Important Notes**

* Nginx does not tolerate another `gzip off` directive - it is already set in the ftdev.utu.fi site configuration file
* SSL certificates for *vm.utu.fi* need to be requested.
* URI vm.utu.fi/sqlite should also reach the PHP file, now only vm.utu.fi/sqlite/ does (or explicit URI).
* When using nested location directives to enable CGI, you apparently cannot use `$fastcgi_script_name` (or `$document_root` to prefix it) - you need to use `$request_filename`!

## phpLiteAdmin - SQLite3 manager

For this server, I chose to install the packages (although as a package, it "only supports Apache");

    apt install phpliteadmin phpliteadmin-themes

Important locations:<br />
`/usr/share/phpliteadmin/` Directory where the application is deposited.<br />
`/var/lib/phpliteadmin/` Directory where the SQLite database files are expected to be located in (by default).

**Configuring phpLiteAdmin**:<br />
`/etc/phpliteadmin.config.php`:
```php
$password = 'RETRACTED';
$directory = '/var/lib/phpliteadmin';
$theme = 'phpliteadmin.css';
```

And finally, link a theme CSS for the UI:

    ln -s themes/Modern/phpliteadmin.css

**REMEMBER to restart nginx!**

# Things Specific to This Server

ACL is enabled in this system (file permissions have that extra `+` sign). Use `getfacl` and `setfacl` commands.

    setfacl -m u:jasata:rwx /var/www/vm.utu.fi

Details : <br />
`-m`: modify the current ACL(s) of file(s)<br />
`u`: Indicate a user<br />
`jasata`: Name of the user<br />
`rwx`: Permissions which you want to set
`/var/www/vm.utu.fi`: Name of the file/directory

Next you need to add user to www-data group:

    usermod -a -G www-data jasata
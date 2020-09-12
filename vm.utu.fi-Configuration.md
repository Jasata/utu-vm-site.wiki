*This page attempts to collect all configuration items as they have been implemented.*<br />
* Ubuntu 18.04.3 LTS (Bionic Beaver)
* Python 3.6.8

## GitHub Deploy Keys

Source: [GitHub Blog](https://github.blog/2015-06-16-read-only-deploy-keys/)

If necessary, generate SSH keys: `ssh-keygen -t rsa -b 4096`.

Repository owner needs to add the public RSA key (`~/.ssh/id_ras.pub`) from vm.utu.fi user (who will deploy new versions), as a Deploy Key to the repository. Once done, `git clone` **could** work as:

    git clone git@github.com:Jasata/utu-vm-site.git /var/www/vm.utu.fi/

**But it won't**, not until ACL access is grated to the user (see at the end of this page).

## PHP 7.2

For this version of Ubuntu, repository offers PHP version 7.2 (Debian 10 has 7.3). Supposedly both work just as fine for what we need it for - which is to run [*phpLiteAdmin*](https://www.phpliteadmin.org/download/). For this we need packages:

    apt install php7.2 php7.2-fpm php7.2-sqlite3 php7.2-mbstring

## Virtual Host

Two FQDNs point to the server; ftdev.utu.fi and vm.utu.fi. ftdev site appears to be configured in the `/etc/nginx/sites-available/downloads`.

Site configuration file for vm.utu.fi was added:<br />
`/etc/nginx/sites-available/vm.utu.fi`:
```nginx
# Shared (bundled) certificate with ftdev.utu.fi
ssl_certificate /etc/ssl/certs/ftdev_utu_fi_bundle.pem;
ssl_certificate_key /etc/ssl/private/ftdev.utu.fi-rsa.key;
#gzip off;

# Redirect HTTP requests to HTTPS
server {
    listen       80;
    listen       [::]:80;
    server_name  vm.utu.fi;
    return       301 https://vm.utu.fi$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443;

    error_log /var/log/nginx/vm.utu.fi.error.log warn;
    access_log /var/log/nginx/vm.utu.fi.access.log;

    #root /var/www/vm.utu.fi;
    server_name vm.utu.fi;
    index index.html;

    #location / {
    #    try_files $uri $uri/ =404;
    #}
    location / {
        include uwsgi_params;
        client_max_body_size 40M;
        uwsgi_pass unix:/run/uwsgi/app/vm.utu.fi/vm.utu.fi.socket;
        uwsgi_buffering off;
    }
    location /sqlite {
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
}

```
**Important Notes**

* Default request size is 1 MB, which is too little for effective non-parallel Flow.js upload. Location specific setting (`client_max_body`) is set to 40 MB, allowing non-size-constrained Flow.js to use chunk sizes up to 20 MB (because, without size constraint, the last chunk can be up to twice the configured size).
* For Server-Sent Events (SSE), **UWSGI buffering must be disabled** (`uwsgi_buffering off;`), or otherwise client-size event listeners get a huge pile of messages every once-in-a-blue-moon (when the UWSGI decided that it has buffered enough and actually sends the content out).
* Nginx does not tolerate another `gzip off` directive - it is already set in the ftdev.utu.fi site configuration file (why it gets cranky about the same setting in two different sites... I don't understand).
* If location `/sqlite` is added with `/` (=`/sqlite/`), URI `vm.utu.fi/sqlite` no longer match (only `vm.utu.fi/sqlite/`).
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

ACL is enabled in this system (file permissions have that extra `+` sign). Use `getfacl` and `setfacl` commands (`-m` to modify).

    getfacl /var/www/vm.utu.fi
    setfacl -m u:jasata:rwx /var/www/vm.utu.fi
    setfacl -m g:www-data:rwx /var/www/vm.utu.fi

Details : <br />
`-m`: modify the current ACL(s) of file(s)<br />
`u`: Indicate a user<br />
`g`: Indicate a group<br />
`jasata`: Name of the user<br />
`rwx`: Permissions which you want to set<br />
`/var/www/vm.utu.fi`: Name of the file/directory

Next you need to add user to www-data group:

    usermod -a -G www-data jasata

# Flask

    apt install -y nginx python3-dev python3-pip python3-flask sqlite uwsgi uwsgi-plugin-python3

## Configure uwsgi

**NOTE:** It is important that the file suffix of this configuration file is `.ini` in order for it to be read in correctly!

`/etc/uwsgi/apps-available/vm.utu.fi.ini`:
```ini
[uwsgi]
plugins = python3
module = application
callable = app
# Execute in directory...
chdir = /var/www/vm.utu.fi/

# Execution parameters
master = true
processes = 1
threads = 4

# Logging (cmdline logging directive overrides this, unfortunately)
logto=/var/log/uwsgi/uwsgi.log

# Credentials that will execute Flask
uid = www-data
gid = www-data

# Since these components are operating on the same computer,
# a Unix socket is preferred because it is more secure and faster.
socket = unix:/run/uwsgi/app/vm.utu.fi/vm.utu.fi.socket
chmod-socket = 664

# Clean up the socket when the process stops
vacuum = true

# This is needed because the Upstart init system and uWSGI have
# different ideas on what different process signals should mean.
# Setting this aligns the two system components, implementing
# the expected behavior:
die-on-term = true
```
Link it to enabled applications:

    ln -s /etc/uwsgi/apps-available/vm.utu.fi.ini  /etc/uwsgi/apps-enabled/vm.utu.fi.ini

## Configure Nginx for Flask application

Add location directive to handle content with uwsgi - it will serve static content with with very little added latency.

`/etc/nginx/sites-available/vm.utu.fi`:
```nginx
server {
    ...
    location / {
        include uwsgi_params;
        uwsgi_pass unix:/run/uwsgi/app/vm.utu.fi/vm.utu.fi.socket;
    }
}
```

Add `client_max_body_size` directive to `/etc/nginx/nginx.conf`:
```nginx
html {
    ...
    client_max_body_size 100M;
}
```

NOTE: Some claim to have difficulties with this setting, unless it is the very last thing in the `html` block. I have not had any such problems, but if such a thing would surface, this might be worth remembering.

## Create instance file

TBA (`/var/www/vm.utu.fi/instance/application.conf`)

## Create database

TBA (`/var/www/vm.utu.fi/application.sqlite3`) - Just do it as a root and set ownership to www-data.www-data when done.
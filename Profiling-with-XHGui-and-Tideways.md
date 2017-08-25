# Instructions

Profiling with XHGui and Tideways require some steps to download, install and configure properly required tools.
Projects detailed installation and configuration informations can be found in every project homepage.
We briefly describe a basic installation on unix machine and an example vhost setup to profile a BEdita instance.

In our installation example `$XHGUI_HOME` is `/var/www/xhgui` and `$BEDITA_HOME` is `/var/www/be4.lcl`.

## Install XHGui requirements

XHGui (https://github.com/perftools/xhgui)

XHGui requirements:

 * PHP >= 5.5
 * MongoDB PHP Extension >= 1.3.0
 * MongoDB >= 2.2.0
 * Tideways

### Install PHP >= 5.5

```
$ sudo apt-get install php5.5
```

### Install MongoDB PHP Extension >= 1.3.0

```
$ sudo pecl install mongodb
```

### Install MongoDB >= 2.2.0

Mongo (https://www.mongodb.com)
```
$ sudo apt-get install mongo
```

### Install Tideways

Tideways (https://tideways.io). Download from https://tideways.io/profiler/downloads.
Create `/etc/apt/sources.list.d/tideways.list` with contents:
```
deb http://s3-eu-west-1.amazonaws.com/qafoo-profiler/packages debian main
```

Install the Tideways packages:
```
$ wget -qO - https://s3-eu-west-1.amazonaws.com/qafoo-profiler/packages/EEB5E8F4.gpg | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install tideways-daemon tideways-php tideways-cli
```

Restart apache.
```
$ sudo service apache2 restart
```

Download latest Tideways.php (https://github.com/tideways/profiler/releases). Put this file into your extension directory.
```
$ php -r 'echo ini_get("extension_dir")."\n";'
$ cp Tideways.php /path/to/php/lib
```

Enable the extension in your php.ini:
```
extension=tideways.so
tideways.api_key=set your key
```
## Install XHGui

XHGui (https://github.com/perftools/xhgui).
Download or clone project.

```
$ git clone https://github.com/perftools/xhgui.git /var/www/xhgui
$ sudo chmod -R 0777 /var/www/xhgui/cache
```

Start a MongoDB instance. XHGui uses the MongoDB instance to store profiling data.

```
$ mongo
```

If your MongoDB setup uses authentication, or isn't running on the default port and localhost, update XHGui's config/config.php so that XHGui can connect to your mongod instance.

Add indexes:
```
$ mongo
> use xhprof
> db.results.ensureIndex( { 'meta.SERVER.REQUEST_TIME' : -1 } )
> db.results.ensureIndex( { 'profile.main().wt' : -1 } )
> db.results.ensureIndex( { 'profile.main().mu' : -1 } )
> db.results.ensureIndex( { 'profile.main().cpu' : -1 } )
> db.results.ensureIndex( { 'meta.url' : 1 } )
```

Run XHGui's install script. The install script downloads composer and uses it to install the XHGui's dependencies.

```
$ cd /var/www/xhgui
$ php install.php
```

### Setup XHGui

Create configuration as follows:
```
$ cd /var/www/xhgui/config
$ cp config.default.php config.php
```
Edit file `config.php` if necessary; to enable continous profiling, modify `profiler.enable` function as follows:
```
    'profiler.enable' => function() {
        return true;
        //return rand(1, 100) === 42;
    },
```

### Setup vhost

Installing and configuring XHGui + Mongo + Tideways, no code changes are needed in BEdita4.
Vhost example (profiling enabled through `php_admin_value auto_prepend_file`):
```
<VirtualHost *:80>
	ServerName be4.lcl
	DocumentRoot /var/www/be4.lcl/webroot
	php_admin_value auto_prepend_file "/var/www/xhgui/external/header.php"
	<Directory /var/www/be4.lcl/webroot>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride All
		Order allow,deny
		Allow from all
		Header set Access-Control-Allow-Origin "*"
		Header set Access-Control-Allow-Methods "GET,POST,PATCH,OPTIONS"
		Header set Access-Control-Allow-Headers "origin, x-requested-with, authorization, content-type"
	</Directory>
</VirtualHost>
```
XHGui vhost example:
```
<VirtualHost *:80>
	ServerName xhgui.lcl
	DocumentRoot /var/www/xhgui/webroot
	<Directory /var/www/xhgui/webroot>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride All
		Order allow,deny
		Allow from all
	</Directory>
</VirtualHost>
```

Add to `/etc/hosts` the following lines:
```
127.0.0.1 be4.lcl
127.0.0.1 xhgui.lcl
```

Restart apache.
```
$ sudo service apache2 restart
```

Open local XHGui at http://xhgui.lcl with your browser.
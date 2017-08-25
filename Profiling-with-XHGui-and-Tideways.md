# Instructions

Profiling with XHGui and Tideways requires some additional tools to be installed and configured.

## Requirements

XHGui (https://github.com/perftools/xhgui) requirements:

 * PHP >= 5.5 - already satisfied by BEdita 4
 * MongoDB PHP Extension >= 1.3.0
 * MongoDB >= 2.2.0
 * Tideways - see https://tideways.io/profiler/downloads - below some instructions for Debian/Ubuntu

## Install

Make sure all required tools are installed then follow XHGui installation steps here https://github.com/perftools/xhgui#installation

## Setup

Create configuration copying from default, like this:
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

## Profile a BEdita4 instance

The simplest way to profile a BE4 instance, having already setup XHGui + Mongo + Tideways, is explained here https://github.com/perftools/xhgui#profile-an-application-or-site using `auto_prepend_file` directive.

A `vhost` example with Apache may look like:

```
<VirtualHost *:80>
	ServerName be4.lcl

	php_admin_value auto_prepend_file "/var/www/xhgui/external/header.php"

	DocumentRoot /var/www/be4.lcl/webroot
        ......
        ......
</VirtualHost>
```

***

### Quick Install Tideways

See https://tideways.io/profiler/downloads.

On Debian/Ubuntu create `/etc/apt/sources.list.d/tideways.list` with contents:
```
deb http://s3-eu-west-1.amazonaws.com/qafoo-profiler/packages debian main
```

Install the Tideways packages:
```
$ wget -qO - https://s3-eu-west-1.amazonaws.com/qafoo-profiler/packages/EEB5E8F4.gpg | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install tideways-daemon tideways-php tideways-cli
```

Restart apache (or nginx).
```
$ sudo service apache2 restart
```
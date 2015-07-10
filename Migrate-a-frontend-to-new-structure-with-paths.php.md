## Update your repository

- Create a `path.php.sample` in your `/config` folder (you can use this [template](https://github.com/bedita/boilerplate/blob/master/config/paths.php.sample))
- Move your `/webroot/index.php.sample` to `/webroot/index.php` and update the file (you can use this [template](https://github.com/bedita/boilerplate/blob/master/webroot/index.php))
- Remove from `.gitignore` the `webroot/index.php` rule, and add `config/paths.php`

# Do not `git pull` on your deploy server until...

you have created a `path.php` in the remote `/config` folder (you can use this [template](https://github.com/bedita/boilerplate/blob/master/config/paths.php.sample)), and **CHECKED THE CORRECT REFERENCES!**
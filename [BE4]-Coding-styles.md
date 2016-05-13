# PHP

We follow [CakePHP v3 coding styles](http://book.cakephp.org/3.0/en/intro/conventions.html#model-and-database-conventions) based on [PSR-2 coding style](http://www.php-fig.org/psr/psr-2/)

All developers should use PHP CodeSniffer with [CakePHP coding standards](https://github.com/cakephp/cakephp-codesniffer) included in the project. 

Using `phpcs` provided in BE4 vendors you may activate it this way:
```bash
vendor/bin/phpcs --config-set CakePHP /path-to-bedita4/vendor/cakephp/cakephp-codesniffer/
```
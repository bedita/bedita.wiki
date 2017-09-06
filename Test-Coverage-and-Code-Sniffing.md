Test coverage is necessary for each new parts developed.
Code sniffing is highly recommended.

# Test coverage - phpunit

Launch phpunit on all files
```
$ vendor/bin/phpunit
```

Launch phpunit on single file
```
$ vendor/bin/phpunit path/to/file
```

# Code Sniffing - phpcs

Use CakePHP code sniffer
```
$ cd /path/to/bedita4
$ vendor/bin/phpcs --config-set installed_paths vendor/cakephp/cakephp-codesniffer
$ vendor/bin/phpcs --config-set default_standard CakePHP
$ vendor/bin/phpcs --config-set colors 1
```

Check installed coding standards
```
$ vendor/bin/phpcs -i
The installed coding standards are PHPCS, Squiz, MySource, PSR1, PEAR, PSR2, Zend and CakePHP
```

Perform check on BEdita4 PHP files
```
$ vendor/bin/phpcs -n -p --extensions=php --standard=vendor/cakephp/cakephp-codesniffer/CakePHP --ignore=/Migrations/,/Seeds/ ./config ./src ./tests ./plugins/*/*/config ./plugins/*/*/src ./plugins/*/*/tests
```


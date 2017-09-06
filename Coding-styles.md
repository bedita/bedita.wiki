# PHP

We follow [CakePHP v3 coding styles](http://book.cakephp.org/3.0/en/intro/conventions.html#model-and-database-conventions) based on [PSR-2 coding style](http://www.php-fig.org/psr/psr-2/)

All developers should use PHP CodeSniffer with [CakePHP coding standards](https://github.com/cakephp/cakephp-codesniffer) included in the project. 

Using `phpcs` provided in BE4 vendors you may activate it this way:
```bash
vendor/bin/phpcs --config-set CakePHP /path-to-bedita4/vendor/cakephp/cakephp-codesniffer/
```

# SQL 

For table names, field names, foreing keys and join tables names we use [CakePHP Database conventions] (http://book.cakephp.org/3.0/en/intro/conventions.html#model-and-database-conventions)

In general we make use of this [SQL Style Guide](http://www.sqlstyle.guide/) - but, as a rule of thumb, CakePHP conventions take precedence in case of conflicts.

For example valid rules are:
 * use `id` as primary key, where it makes sense
 * join tables should be named after their model tables, arranged in alphabetical order: use `apples_zebras` and not `zebras_apples`
 * primary key constraints may not have a name - use `PRIMARY KEY(field)` is fine - but if they have a name it should follow the rules below
 * ALL constraints (apart from primary keys with no name) must be named according to the following naming convention: `<tablename>_<constraintname>_<suffix>` (like `users_name_uq` or `profiles_userid_idx`) where `constraintname` may be a field name, but MUST be a unique name between table constraints; `tablename` and `constraintname` should not contain underscore `_` characters, for table names simply remove them; `suffix` depends on the constraint type and should be one of:
  - primary key	`_pk`
  - foreign key	`_fk`
  - index       `_idx`
  - unique	`_uq`
  - check       `_ck`
  - not null	`_nn`
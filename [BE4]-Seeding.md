To seed data in a BEdita project you may use some seed classes that use [CakePHP Migrations](https://book.cakephp.org/3.0/en/migrations.html) available in `plugins/BEdita/Core/config/Seeds` or you can create new ones.

To seed a new simple document via shell command just launch from root folder:
```bash
$ bin/cake migrations seed --seed DocumentsFakerSeed -p BEdita/Core
```

With a simple bash trick you can seed more documents using:
```bash
$ seq 20 | xargs -I{} bin/cake migrations seed --seed DocumentsFakerSeed -p BEdita/Core
```

To prepare BEdita release package follow these steps:

### Generate the package

1. switch your working copy to the branch on which build the package
```bash
git checkout branch-to-release
```
1. verify i18n running the shell scrit
```bash
./cake.sh gettext update
```
verify 100% italian translations. If some missing edit the .po files, commit and push.
1. verify all unit tests
1. edit ```bedita-app/config/bedita.ini.php``` and update the version variables
```php
$config["userVersion"] = "BEdita 3.2";
$config["majorVersion"] = "3.2";
$config["codenameVersion"] = "Populus";
```
commit and push.
1. edit ```Doxyfile``` property ```PROJECT_NUMBER = "3.2 Populus"```. Commit and push.
1. generate CHANGELOG running the shell script
```bash
./cake.sh deploy changelog
```
The interactive script generates a change log file named ```changelog-tag_start-tag-branch_branch-name.md``` in ```bedita-app/tmp/logs/``` folder. Check it and edit where it is needed then append the content to ```CHANGES``` file after the **# ChangeLog** row.
Commit and push.
1. generate the package with the shell script
```bash
./cake.sh deploy release
```
1. test the package generated installing it

### Create tag and branch

1. create git tag as **MAJOR-number.MINOR-number.PATCH-number** (3.2.0) or **MAJOR-number.MINOR-number.PRERELEASE-code** (3.2.beta)
```bash
git tag -a 3.2.0 -m 'BEdita 3.2.0 release'
git push origin 3.2.0
```
1. once the tag is pushed, go to https://github.com/bedita/bedita/releases and create a release linked to that tag
1. **If it's a major version** create a new branch as **MAJOR-number.MINOR-number-codename**
```bash
git branch 3.2-populus
git push origin 3.2-populus
```
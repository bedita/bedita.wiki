This page refers to **BEdita v3** - see [[Wiki Home|Home]] for **BEdita v4**

***

To prepare BEdita3 release packages follow these steps:

### Generate the package

1. switch your working copy to the branch on which build the package
 
 ```bash
 git checkout branch-to-release
 ```
1. verify i18n running the shell scrit
 
 ```bash
 ./cake.sh gettext update
 ```
 verify 100% italian translations. If some missing edit the .po files.
1. edit ```bedita-app/config/bedita.ini.php``` and update the version variables
 
 ```php
 $config['version'] = '3.2.0';
 $config['codenameVersion'] = 'Populus';
 ```
1. edit ```Doxyfile``` property ```PROJECT_NUMBER = "3.2 Populus"```.
1. generate CHANGELOG running the shell script
 
 ```bash
 ./cake.sh deploy changelog
 ```
 The interactive script generates a change log file named ```changelog-tag_start-tag-branch_branch-name.md``` in ```bedita-app/tmp/logs/``` folder. Check it and edit where it is needed then append the content to ```CHANGES``` file after the **# ChangeLog** row.

1. check release code name ```$rel["releaseCodeName"]``` in ```bedita-app/vendors/shells/release.cfg.php```
1. check BEdita version in ```<titles>``` tag and in view title in ```setup/views``` files
1. commit local changes and push to remote repository
1. **Verify all unit tests**.
 Generally they are automatic tested by [Travis CI](https://travis-ci.org/bedita/bedita) (if for some reason Travis CI doesn't work proceed to verify unit test manually):
 * go to https://travis-ci.org/bedita/bedita in *Current* tab should be displayed the last commit on the branch to release (if not wait a moment or see *Build History*)
 * wait Travis CI to finish the automatic test of the build then if it passed proceed with package creation else fix unit tests that don't work.

1. generate the package with the shell script
 
 ```bash
 ./cake.sh deploy release
 ```
1. test the package generated installing it. If it's ok create the *tar.gz*

### Create tag and branch

1. create git tag as **vMAJOR-number.MINOR-number.PATCH-number** (v3.2.0) or **vMAJOR-number.MINOR-number.PRERELEASE-code** (v3.2.beta)

 ```bash
 git tag -a v3.2.0 -m 'BEdita 3.2.0 release'
 git push origin v3.2.0
 ```
1. **If it's a major version** create a new branch as **MAJOR-number-codename**

 ```bash
 git branch 3-corylus
 git push origin 3-corylus
 ```
1. once the tag is pushed, go to https://github.com/bedita/bedita/releases and create a release linked to that tag and referred @ relative branch. **First of all choose branch then tag** because if you choose tag the branch isn't visible anymore.
Upload the package *tar.gz* to the release just created. The release description (usually similar to bedita.com news) has to contain a link to change log (on Github choose the right branch navigate to CHANGES.md, click on it and copy the link next to the related title)

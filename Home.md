Welcome to the bedita wiki!

 * BEdita website: http://www.bedita.com/
 * BEdita docs: http://docs.bedita.com/
 * BEdita api doc: http://api.bedita.com/
 * BEdita support on Google Group: https://groups.google.com/forum/#!forum/bedita

Tips to install BEdita

When you have cloned BEdita from git, you can install BEdita using the install wizard.
In order to use the wizard, you have to follow some simple steps:

 1. go to your environment BEDITA root

 * cd /var/www/bedita

 2. set write permits for some folders

 * chmod a+w -R bedita-app/tmp/
 * chmod a+w -R bedita-app/webroot/files/
 * chmod a+w -R bedita-app/config/

 3. create webroot index.php from index.php.sample

 * cd /var/www/bedita/bedita-app/webroot
 * mv index.php.sample index.php

Now you can use the BEdita install wizard, opening with a browser the url http://localhost/bedita
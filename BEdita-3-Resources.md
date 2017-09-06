This is the main **BEdita v3** wiki page

 * BEdita website: https://www.bedita.com/
 * BEdita3 docs: http://docs3.bedita.net
 * BEdita3 REST API documentation: https://docs.bedita.net/en/stable/
 * BEdita3 PHP apidoc: https://apidoc.bedita.net/3-stable/
 * BEdita support on Google Group: https://groups.google.com/forum/#!forum/bedita (dismissed)

***

Tips to install BEdita3

When you have cloned BEdita from git, you can install BEdita using the install wizard.
In order to use the wizard, you have to follow some simple steps:

1. go to your environment BEDITA root
    * cd /var/www/bedita

2. set write permits for some folders
    * chmod a+w -R bedita-app/tmp/
    * chmod a+w -R bedita-app/webroot/files/
    * chmod a+w -R bedita-app/conf

Now you can use the BEdita install wizard, opening with a browser the url http://localhost/bedita
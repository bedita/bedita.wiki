* create `changelog` with BEdita3 script `./cake.sh deploy changelog` - not working with 2FA(!) - should use `token` auth in those cases
* update `CHANGES.md` file in BE4 repo
* [optional] better use fresh clone for next step `git clone git@github.com:bedita/bedita -b 4-cactus` 
* `make release VERSION=4.x.x GITHUB_USER=### GITHUB_TOKEN=###` use GITHUB_TOKEN if 2FA is enabled
  * this will do a lot of things, create tags, update api and core repo. update version in `Core/config/bedita.ini`.... 

* replace remote URL of https://manage.bedita.net/multimedia/view/2169 with with link taken from .zip and .tar.gz created in github (example: https://github.com/bedita/bedita/releases/download/v4.0.0-RC/BEdita-4-0-0-RC.cactus.33427df.zip)

* create release notes on github & news on bedita.com (same content) - change https://manage.bedita.net/documents/view/113 and Download relation accordingly

* review README.md and docs

* create `changelog` with BEdita3 script `./cake.sh deploy changelog` - not working with 2FA(!) - should use `token` auth in those cases
* update `CHANGES.md` file in BE4 repo
* [optional] better use fresh clone for next step `git clone git@github.com:bedita/bedita -b 4-cactus` 
* `make release VERSION=4.x.x GITHUB_USER=### GITHUB_TOKEN=###` use GITHUB_TOKEN if 2FA is enabled
  * this will do a lot of things, create tags, update api and core repo. update version in `Core/config/bedita.ini`.... 

* add new media with remote URL of `tar.gz` in manage.bedita.net - taken from source .zip and .tar.gz created by github
* create release notes on github & news on bedita.com (same content) - change https://manage.bedita.net/documents/view/113 and Download relation accordingly

* review README.md and docs

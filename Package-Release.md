* create `changelog` with BEdita3 script `./cake.sh deploy changelog` - not working with 2FA(!) - should use `token` auth in those cases
* update `CHANGES.md` file in BE4 repo
* [optional] better use fresh clone for next step `git clone git@github.com:bedita/bedita -b 4-cactus` 
* `make release VERSION=v4.x.x GITHUB_USER=### GITHUB_TOKEN=###` use GITHUB_TOKEN if 2FA is enabled
  * this will do a lot of things, create tags, update api and core repo. update version in `Core/config/bedita.ini`.... 

* create release notes on github & news on bedita.com (same content)
* review README.md and docs

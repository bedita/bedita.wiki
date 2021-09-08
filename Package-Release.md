* create temporary changelog file with `bin/cake change_log` script
* update `CHANGES.md` file and push in BE4 repo (`4-cactus` branch)
* use fresh clone for next step using `git clone git@github.com:bedita/bedita -b 4-cactus` 
* `make release VERSION=4.x.x GITHUB_USER=### GITHUB_TOKEN=###` use GITHUB_TOKEN if 2FA is enabled
  * this will do a lot of things, create tags, update version in `Core/config/bedita.ini`.... 

* replace remote URL of https://manage.bedita.net/multimedia/view/2169 with with remote link of `.zip` file like (https://github.com/bedita/bedita/releases/download/untagged-e0ddfa376bfc0f58e71f/bedita-4-4-0.zip)

* create release notes on github & news on bedita.com (same content) - change https://manage.bedita.net/documents/view/113 and Download relation accordingly

* review README.md and docs

* using an up to date `5-salix` branch create a release changelog file with `bin/cake change_log <YYYY-MM-DD> 4.x.x` => where the start date `<YYYY-MM-DD>` can be the day after previous release - a `changelog-4.x.x.md` file is generated. Works in the same way with `5.x.x` versions. Tip: you can use `git log --tags --simplify-by-decoration` to find the desired start date.

* update `CHANGES.md` file (using the one generated above) and push in the corresponding repo (`4-cactus` branch for `4.x.x`, `5-salix` for `5.x.x`)

* create a fresh clone using `git clone git@github.com:bedita/bedita -b 4-cactus` (or `-b 5-salix`)

* enter this repo and launch `make release VERSION=4.x.x GITHUB_USER=### GITHUB_TOKEN=###` use GITHUB_TOKEN if 2FA is enabled (use `5.x.x` on `5-salix`)
  * this will do a lot of things like create tags, update version in `Core/config/bedita.ini` 

* create release notes on github 
* on bedita.com:
  * add news (same gh release content) 
  * replace remote URL of https://manage.bedita.net/multimedia/view/2169 with with remote link of `.zip` file like (https://github.com/bedita/bedita/releases/download/v4.4.0/bedita-4-4-0.zip)
  * change https://manage.bedita.net/documents/view/113 and Download relation accordingly

* review README.md and docs

DeepWebCash Company operates a package repository for 64-bit Debian-based distributions. If you'd like to try out the binary packages, you can set it up on your system and install DeepWebCash from there.

First install the following dependency so you can talk to our repository using HTTPS:

    sudo apt-get install apt-transport-https

Next add the DeepWebCash master signing key to apt's trusted keyring:

    wget -qO - https://apt.dw.cash/dwcash.asc | sudo apt-key add -

Fingerprint: F1E2 1403 7E94 E950 BA85 77B2 63C4 A216 9C1B 2FA2

Add the repository to your sources:

    echo "deb [arch=amd64] https://apt.dw.cash/ jessie main" | sudo tee /etc/apt/sources.list.d/dwcash.list

Finally, update the cache of sources and install DeepWebCash:

    sudo apt-get update && sudo apt-get install dwcash

Lastly you can run `dwcash-fetch-params` to fetch the zero-knowledge parameters, and set up `~/.dwcash/dwcash.conf` before running DeepWebCash as your local user, as documented in the [Beta Guide](https://github.com/deepwebcash/deepwebcash/wiki/Beta-Guide).

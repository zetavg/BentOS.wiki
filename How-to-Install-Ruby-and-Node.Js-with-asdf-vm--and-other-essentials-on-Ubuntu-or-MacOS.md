## Install asdf
Please follow the instructions in their [Doc](https://asdf-vm.com/#/core-manage-asdf-vm?id=install).


## Install Ruby
```sh
sudo apt install -y libssl-dev zlib1g-dev
asdf plugin add ruby
asdf install ruby 2.7.0
asdf global ruby 2.7.0
```


## Install Node.Js

```sh
sudo apt install curl
asdf plugin add nodejs
bash ~/.asdf/plugins/nodejs/bin/import-release-team-keyring
asdf install nodejs 10.15.0
asdf global nodejs 10.15.0
```


## Install pg

```sh
sudo apt install libpq-dev
gem install pg -v '1.2.3'
```


## Install yarn

```sh
npm install -g yarn
yarn install --check-files
```
# Preparation of development environment

## For Mac User

### Precondition

#### Installing VirtualBox.

1. Visit Virtual Box Download Page: https://www.virtualbox.org/wiki/Downloads
2. Download "VirtualBox 5.0.10 for OS X hosts" from above page.
3. Install "VirtualBox".

#### Installing Vagrant.

1. Visit Vagrant WebPage: https://www.vagrantup.com/downloads.html
2. Download "Vagrant for MAC OS X".
3. Install "Vagrant".


#### Installing Composer.

    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

#### Installing NodeJS and npm.

##### Installing nodebrew.

    $ curl -L git.io/nodebrew | perl - setup
    $ echo "export PATH=$HOME/.nodebrew/current/bin:$PATH" >> ~/.bashrc
    $ source ~/.bashrc
    $ nodebrew help

##### Installing NodeJS and npm.

    $ nodebrew install-binary stable


#### Installing bower and gulp by using npm.

    $ npm install -g bower
    $ npm install -g gulp


#### Installing git-flow.

##### Installing homebrew.

    $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

##### Installing git-flow.

    $ brew install git-flow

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


#### Add vagrant box file to your vagrant.

The command below will takes time because that command includes download process of the vagrant box file which file size is 459MB.

    $ vagrant box add centos71 https://github.com/holms/vagrant-centos7-box/releases/download/7.1.1503.001/CentOS-7.1.1503-x86_64-netboot.box
    $ vagrant box list
    centos71 (virtualbox, 0)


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


### Prepartion for Developent.

#### Clone this repository to your project repository.

† Before this process, we should setup your ssh-key to our repository, so please share your ssh-key to Daisuke.

    $ git clone git@github.com:DaisukeNishide/JobFair.git
    $ cd JobFair

#### Up your virtual machine using vagrant.

    $ vagrant up     ----- Only with this command, your virtual machine will be setup completely for development. While processing, it takes time.

† You should visit the [Vagrantfile](https://github.com/DaisukeNishide/JobFair/blob/develop/Vagrantfile) and check the setting and understand the initial setup shellscript for your information.

#### Installing packages to the project.

    $ cd app
    $ composer install    ----- Installing PHP related packages to your project
    $ npm install         ----- Installing NodeJS related packages to your project
    $ bower install       ----- Installing JavaScript Packages this project is using.
    $ gulp                ----- Compiling the current static files from current development source code.

#### Set up .env file to your project directory.

    $ cp .env.example .env
    $ php artisan key:generate


#### Add hosts setting to your hosts file of Mac.

    $ echo "192.168.33.10 job-fair.dev" | sudo tee -a /etc/hosts


#### Access "job-fair.dev" from your browser.

If it shows like below capture, it's working. ( capture photo will be uploaded later )




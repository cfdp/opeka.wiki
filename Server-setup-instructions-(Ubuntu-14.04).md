_This page is still not completely done, so be patient..._

### Suggestion for setting up the dev stack

Ubuntu 14.04 Virtual Machine with Vagrant (tested on Mac OS X 10.12. 1)

Box:

    https://atlas.hashicorp.com/puphpet/boxes/ubuntu1404-x64

You need to forward port 3000 for the chat connection and 10000 if you want to use Virtualmin.

When booting the vm this error might occur

    [default] GuestAdditions versions on your host (5.1.2) and guest (5.0.26) do not match.

The following plugin might help

    vagrant plugin install vagrant-vbguest

This makes sure the GuestAdditions match.

Update the vm:

    sudo apt-get update && sudo apt-get upgrade -y

Now time to install the LAMP stack - e.g. with Virtualmin:

    https://www.virtualmin.com/download.html

### Setup virtual host and install CuraChat Drupal base

Next task is to setup a virtual host that can run the Drupal site and deploy the CuraChat base code (I have chosen curachat.com as the virtual host name with dev.curachat as alias, but it could be anything):

    cd /home/curachat/public_html

Remove any files that Virtualmin might have put in the directory before cloning the chat base:

    git clone https://github.com/benjamin-dk/cura-chat-base .

You can get a database dump by contacting us at udvikling@greenvolcano.dk.

### Install Node.js

The latest major version that CuraChat has been tested with is 6.x so install that

    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - 
    sudo apt-get install -y nodejs

### Install Opeka

I usually put the Opeka project in the home folder

    cd /home/curachat

    git clone https://github.com/cfdp/opeka.git

Now it is time to install the dependencies via npm.

First add some build dependencies for Ubuntu:

    sudo apt-get install build-essential libssl-dev

currently there is a compatibility problem with the drupal module, so we need to install a custom version

    $ npm install git+https://github.com/benjamin-dk/node-drupal.git
    // $ npm install node-uuid@latest <--needed?
    $ npm install underscore@latest
    $ npm install async@latest
    $ npm install nconf@latest
    $ npm install winston@latest
    $ npm install emoticons@latest
    $ npm install dnode@latest
    $ npm install socket.io@latest
    $ npm install shoe@latest
    $ npm install ecstatic@latest
    $ npm install validator@latest

### Setup symlinks to Drupal theme and Opeka module

Add the symlink to the Opeka module

    cd /home/curachat

    mkdir /home/curachat/public_html/sites/all/modules/custom

    ln -s /home/curachat/opeka/drupal_module /home/curachat/public_html/sites/all/modules/custom/opeka

Add the CuraChat theme to the home folder:

    cd /home/curachat

    git clone https://github.com/cfdp/cura-chat-theme.git

Add symlink to the CuraChat theme

    ln -s /home/curachat/cura-chat-theme /home/curachat/public_html/sites/all/themes/cura-chat-theme

## Warning - deprecated stuff below this line - Archive - Instructions for CuraChat v.1

Contents
* Install Node.js with nvm
* Install the required modules
* Install and configure the CuraChat app
* Configure the Node.js chat app

(See the archive page for older versions of Ubuntu)

## Install Node.js with nvm

Following this (Using nvm for flexibility - and we get npm in the package as well)

https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-an-ubuntu-14-04-server

`sudo apt-get update`

`sudo apt-get install build-essential libssl-dev`

Git is also a requirement, so install that as well, if you didn't already.

To install nvm:

`wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.25.4/install.sh | bash`

Node v. 10 is the current for Ubuntu, so let's go for that

`nvm install 0.10.25`

You may need to tweak your bash profile to get nvm sourced at login (taken from the comments section in the tutorial above):

`vi ~/.bashrc`

And add this to the end:

`source ~/.nvm/nvm.sh`

Now, as root (of course):

`vi /etc/bash.bashrc`

And add this to the end:

`export NVM_SYMLINK_CURRENT=true`

## Install the required modules

Now we need to install the modules that the chat requires. This should be done with npm

Based on this

http://stackoverflow.com/questions/9133784/node-version-manager-nvm-npm-installing-modules-to-common-folder

we need to install the npm modules locally - ie. in the project directory. And if we need any modules available from the command line, they should be installed globally.

So we go to the opeka/nodejs dir and do

`$ npm install drupal@latest`
`$ npm install now@latest`
`$ npm install node-uuid@latest`
`$ npm install underscore@latest`
`$ npm install async@latest`
`$ npm install nconf@latest`
`$ npm install winston@latest`
`$ npm install emoticons@latest`

(@todo: actually this should be done by running `npm init` in the nodejs dir and then the right package.json should be generated to the benefit and general happiness of future generations who can then install the modules by running `npm install <xxx>`.)

While installing drupal, you might get an the error including the text:

`You need to install postgresql-server-dev-X.Y for building a server-side extension or libpq-dev for building a client-side application.`

Solution:

`sudo apt-get install libpq-dev`

Now we need to adjust the socket.io version to the one before v. 1.0, because now.js hasn't been updated to use the latest socket.io

cd to

`/<yourpath>/opeka/nodejs/node_modules/now`

`npm uninstall socket.io`

and then

`npm install socket.io@0.9.16`

It might be necessary to make the symlinks to the executables for node and npm.

cd 

`/usr/local/bin# ln -s /home/<youruser>/.nvm/current/bin/node node`
`/usr/local/bin# ln -s /home/<youruser>/.nvm/current/bin/npm npm`

(@todo - this should not be necessary - something must be messed up with the PATHs. Maybe following the guidelines here can help? 

http://tnovelli.net/blog/blog.2011-08-27.node-npm-user-install.html

http://stackoverflow.com/questions/10081293/install-npm-into-home-directory-with-distribution-nodejs-package-ubuntu)

It might also be necessary to add the node modules to your PATH

`export NODE_PATH=/home/<youruser>/.nvm/current/lib/node_modules`

## Install and configure the CuraChat app

Now it's time to go to your web app directory and install the opeka app in a directory not directly accessible by the web server.

`cd /home/<youruser>/`

`git clone git@github.com:cfdp/opeka.git .`

to setup the Drupal site, you can start out with the CuraChat base repo

`git clone git@github.com:benjamin-dk/cura-chat-base.git`

Now make a symbolic link to the chat module from your Drupal installation

`cd sites/all/modules/custom`

`ln -s /home/<youruser>/opeka/drupal_module opeka `

Activate the opeka module and jquery update - in jquery update remember to use v. 1.7!

If you want to use the CuraChat Bootstrap theme (recommended)

`drush dl bootstrap`

Download the subtheme

`cd /home/<youruser>`

`git clone git@github.com:cfdp/cura-chat-theme.git `

cd to your themes dir and make a symbolic link to the theme

`ln -s /home/<youruser>/cura-chat-theme/ cura-chat-theme`

See more instructions on the Drupal site setup page.

## Configure the Node.js chat app

`cd /home/<youruser>/opeka/nodejs`

setup a new file config.json with the right credentials and remember to protect it from prying eyes














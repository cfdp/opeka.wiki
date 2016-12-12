
### Installing Node.js on Ubuntu 11.10 desktop / 12.04.1 Server and Desktop
Prerequisites: a running LAMP installation, Git

First get the dependencies

    $ sudo apt-get install build-essential
    $ sudo apt-get install curl

Depending on your setup, you might also need OpenSSL libraries and HTTPS certificates. We need it for our chat solutions, so we run

	$ sudo apt-get install python libssl-dev -y

Download the Node.js project, build and install it:

	$ git clone git://github.com/joyent/node.git
	$ git checkout v0.8.18 //(latest 0.8.18 version in our case. Newer versions have not been tested thoroughly.)
	$ ./configure
	$ make
	$ sudo make install

node is installed in /usr/local/include/node as default.

### node_modules needed for Opeka Chat

As npm (the node package manager) is already installed with Node.js, we are ready to move on with the extension modules.

The Node extension modules should be installed in the folder of the program that needs the modules. In our case 

    ~/workspace/web/chatapp/

If you want to use the modules globally on the server, they should be installed with the -g option.

	$ npm install drupal@latest
	$ npm install now@latest	
	$ npm install node-uuid@latest
	$ npm install underscore@latest
	$ npm install async@latest
	$ npm install nconf@latest
	$ npm install winston@latest

This will install the modules in a folder called node_modules
Get Drupal chat module (opeka) and custom javascript chat files

The Drupal module Opeka and the custom .js files for the chat is present in cyberhus git repo, so this should be cloned:

	$ git clone git://github.com/cyberhus/opeka.git
	$ git checkout -b develop origin/develop

Be aware that there might be several branches in play, for the moment the “develop” branch is the latest code from Reveal IT, so this should be checked out.

The “devel.cfdp” branch has a lot of customizations made by CfDP, feel free to check it out.

NOTE!
Cloning the opeka.git repo from Gthub will create a opeka folder that contains all the custom files required except the Drupal installation.

In order to be able to track the custom changes that will happen via Git we recommend NOT to move the files from opeka. Instead use a symbolic link so that the Drupal module folder is linked to the path where the modules is to be installed, e.g. 

    /var/www/opeka.dk/sites/all/modules/custom/opeka.

Here's an example. We made a  folder for our custom .js files called opeka in `~/workspace/web/chatapp/` and put our custom files there.

	~/workspace/web/chatapp/
		node_modules/
			now/
			node-uuid/
			drupal/
			underscore/
			async/
			nconf/
			winston/
		opeka/
			lib/
				opeka.js
				rooms.js
				user.js
			main.js
			package.json
			config.example.json
			config.json

Make a copy of the config.example.json file in the nodejs-folder and call it config.json. The file should have the login credentials for the database initiated above.

### Upgrade Node.js via Git

In case there is need to upgrade to  a newer version, the process is very similar to the installation process.

To upgrade Node.js you need to go back into the cloned repository and pull down the latest source code.

If the source is from a git clone from the node repository, use the git fetch command to get the latest code.

Make sure that Node.js is installed in the default location, otherwise you have to specify the same location where it was initially installed

	$ git tag //to see all the versions available
	$ git checkout vx.x.x //checkout the required version

The upgrade is then performed by using the normal install commands.

	$ ./configure
	$ make
	$ sudo make install

Note
After upgrading the node installation you have to rebuild all the packages.

	$ npm rebuild

There will be a warning message if you do not have a README.md file in your packages.

### Recreating old dev environment
The Node.js project has evolved to the point where the Opeka codebase is no longer compatible to the latest library versions.

If you have troubles getting the above instructions to work, you might try this:

Install node via the aptitude package manager using the legacy repository at https://launchpad.net/~chris-lea/+archive/node.js-legacy

	sudo apt-add-repository ppa:chris-lea/node.js-legacy
	sudo apt-get update

Take the oldest node version for your ubuntu version

	sudo apt-get install nodejs=0.8.25-2chl1~precise1

Get NPM as well

	sudo apt-get install npm=1.3.0-1chl1~precise1

## CuraChat v.1 on Ubuntu 14.04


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
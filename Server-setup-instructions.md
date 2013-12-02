## Installing on Ubuntu 
(tested on 11.10 desktop and 12.04.1 Server and Desktop)

### Installing Node.js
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

In order to be able to track the custom changes that will happen via Git we recommend NOT to move the files from opeka. Instead use a symbolic link so that the Drupal module folder is linked to the path where the modules is to be installed, e.g. /var/www/opeka.dk/sites/all/modules/custom/opeka.

Here's an example. We made a  folder for our custom .js files called opeka in ~/workspace/web/chatapp/ and put our custom files there.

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

## Setup Drupal site
Setup a Drupal 7 site as you normally would. 

1. Make a symbolic link called opeka in  sites/all/modules/custom, and point it to  the drupal files in the cloned repo,
1. make sure all file permissions are ok in the Drupal directories, 
1. enable the module, 
1. adjust the module permissions 
1. and you should be good to go.

Note: Remember to set the configuration settings under Configuration > Web Services > Opeka chat system. Here you have to use the path for the Opeka server URL, provided in the example.

Note: In order to start the server, in the terminal, navigate to the location of the main.js file and run the command:

$ node main.js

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

Recreating the old dev environment
Now that the node.js project has evolved to the point where the opeka codebase is no longer compatible to the latest library versions.

Install node via the aptitude package manager using the legacy repository at https://launchpad.net/~chris-lea/+archive/node.js-legacy

sudo apt-add-repository ppa:chris-lea/node.js-legacy
sudo apt-get update

Take the oldest node version for your ubuntu version

sudo apt-get install nodejs=0.8.25-2chl1~precise1

Get NPM as well

sudo apt-get install npm=1.3.0-1chl1~precise1

Make sure you have the jQuery update module for Drupal to be able to run jQuery 1.7.

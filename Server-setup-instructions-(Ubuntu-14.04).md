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


The following environment has been tested and works:

    curachat@vm:~/opeka/nodejs$ node -v
    v6.9.4

    curachat@vm:~/opeka/nodejs$ mysql -V
    mysql  Ver 14.14 Distrib 5.5.54, for debian-linux-gnu (x86_64) using readline 6.3

    curachat@vm:~/opeka/nodejs$ php -v
    PHP 5.5.9-1ubuntu4.20 (cli) (built: Oct  3 2016 13:00:37) 
    Copyright (c) 1997-2014 The PHP Group
    Zend Engine v2.5.0, Copyright (c) 1998-2014 Zend Technologies
    with Zend OPcache v7.0.3, Copyright (c) 1999-2014, by Zend Technologies

### Setup virtual host and install CuraChat Drupal base

Next task is to setup a virtual host that can run the Drupal site and deploy the CuraChat base code (I have chosen curachat.com as the virtual host name with dev.curachat as alias, but it could be anything):

    cd /home/curachat/public_html

Remove any files that Virtualmin might have put in the directory before cloning the chat base:

    git clone https://github.com/benjamin-dk/cura-chat-base .

You can get a database dump by contacting us at udvikling@greenvolcano.dk.

Import the database and make sure the virtual host user can connect.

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

The package.json reflects a working setup so use that for installing the modules.

    $ npm install

(Currently there is a compatibility problem with the drupal module, therefore the need to install a custom version)

Your module list should look something like this:

    curachat@vm:~/opeka/nodejs/node_modules$ npm list --depth=0

```
├── async@2.6.1
├── browserify@16.2.3
├── date-format@1.2.0
├── dnode@1.2.2
├── drupal@0.5.3 (git+https://git@github.com/benjamin-dk/node-drupal.git#6332d12272e779a1d03b89a673e11c42b628a271)
├── ecstatic@2.2.1
├── emoticons@0.1.8
├── expect.js@0.3.1
├── forever@0.10.11
├── ipstack@0.1.1
├── nconf@0.8.5
├── node-uuid@1.4.8
├── php-unserialize@0.0.1
├── shoe@0.0.15 (git+https://git@github.com/benjamin-dk/shoe.git#83866a12723876fdb25df5823eacc1287de021ad)
├── socket.io@1.7.4
├── underscore@1.9.1
├── useragent@2.3.0
├── validator@7.2.0
└── winston@2.4.4
```

### Setup symlinks to Drupal theme and Opeka module

Add the symlink to the Opeka module

    cd /home/curachat

    mkdir /home/curachat/public_html/sites/all/modules/custom

    ln -s /home/curachat/opeka/drupal_module/ /home/curachat/public_html/sites/all/modules/custom/opeka

Add the CuraChat theme to the home folder:

    cd /home/curachat

    git clone https://github.com/cfdp/cura-chat-theme.git

Add symlink to the CuraChat theme

    ln -s /home/curachat/cura-chat-theme/ /home/curachat/public_html/sites/all/themes/cura-chat-theme

**Important note:** You must have [Bootstrap](https://www.drupal.org/project/bootstrap) theme (7.x-3.x) downloaded to make this theme work. Also required is the [jquery_update](https://www.drupal.org/project/jquery_update) module.

### Setup config files

Add the correct database and user information to the Drupal settings.php file

We also need to supply the right credentials for the chat

    cp /home/curachat/opeka/nodejs/config.json.example /home/curachat/opeka/nodejs/config.json

Fill in the correct information

You can now login to the Drupal site (with the credentials given along with the database)

### Add correct path to connect.js

Go to

http://dev.curachat/admin/config/services/opeka

In the field Opeka server URL add:

    http://dev.curachat:3000/connect.js

### Time to chat!

Start the Node.js chat:

    cd /home/curachat/opeka/nodejs/

    node main.js

Login to the chat as counselor by going to

http://dev.curachat/admin/opeka

Access the chat as anonymous client by going to

http://dev.curachat/opeka

(remember to adjust the settings in /home/curachat/opeka/nodejs/config.json to allow rooms to be listed)
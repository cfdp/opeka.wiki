## Configuring Upstart and Forever scripts
By setting up an upstart script on your Ubuntu installation, the chat app can be started and stopped with the Forever functionality from the Opeka module.

It takes a bit of tweaking,  though...

1. Make sure the Forever node module is installed globally
1. The the cfdpchat-app.example.conf script (located in the Drupal Opeka modules script folder) must be updated with the right paths
1. Rename the script to cfdpchat-app.conf and place it in the /etc/init folder with the proper permissions (root:root 644)
1. Make the script sudoable by www-data (this method might not work if you don't have full root access to the server).
1. Restart Apache

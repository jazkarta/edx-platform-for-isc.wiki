Welcome to the edx-platform-for-isc wiki!

# Setting up an ISC testing environment
bryanlandia ran into too many issues getting the ISC.git configuration to work, so we aren't presently using all of the custom Vagrantfile/ansible configuration at https://github.com/ISCLC/ISC/ (master). We've created a branch 'birch' at https://github.com/ISCLC/ISC/ but right now are just using it to version any configuration (server-vars.yml) changes.  bryanlandia needs to do some more investigation into using the ansible/ directory from ISC.git(birch branch) and seeing which customizations in https://github.com/ISCLC/ISC/blob/birch/Vagrantfile can be kept/should be changed.
 
So for now (June 12, 2015), we are using the official Birch edx release for the Vagrant/VBox setup and configuration, not the github.com/Jazkarta/ISC setup, and are manually changing the edx-platform release and manually cloning the isc theme.  

Make sure you have the VBGuest plugin

    vagrant plugin install vagrant-vbguest

Make a new directory for your Vagrant config and `cd` to it
Download the Devstack Vagrantfile from 

    curl -L https://raw.github.com/edx/configuration/master/vagrant/release/devstack/Vagrantfile > Vagrantfile

Set an environment variable to specify that Vagrantfile downloads the box for Birch named release

    OPENEDX_RELEASE='named-release/birch'; export OPENEDX_RELEASE

Build your Vagrant/VBox vm with

    vagrant up

When this finishes

    vagrant ssh

Switch to our isc fork of edx-platform's `named-release/birch` branch

    cd /edx/app/edxapp
    rm -rf edx-platform

(you may have to `sudo umount edx-platform` first)

    git clone --single-branch -b named-release/birch https://github.com/jazkarta/edx-platform-for-isc edx-platform
    sudo chown -R edxapp edx-platform
    sudo chgrp -R edxapp edx-platform

Clone the ISC theme

    cd ../themes
    git clone --single-branch -b birch https://github.com/ISCLC/edx-theme isc
    sudo chown -R edxapp isc
    sudo chgrp -R edxapp isc
    sudo su edxapp    

Manually update the cms and lms env files to use our theme. Change these lines in `/edx/app/edxapp/lms.env.json` and `/edx/app/edxapp/cms.env.json`:
    
    "THEME_NAME": "isc",
    "USE_CUSTOM_THEME": true,

Start a server

    cd ./edx-platform
    paver devstack lms






    

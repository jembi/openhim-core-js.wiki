OpenHIM Installation Using Puppet Scripts
=========================================

Setting up the OpenHIM can seem like quite a daunting task, but this can be made a lot easier by using our Puppet scripts. A Puppet script allows you to setup the entire OpenHIM core or OpenHIM console all from one file. If you follow the steps found below you should have your OpenHIM instance up and running after only a couple of minutes! 

### Pre-requisites
* You have root or sudo access to the server you will be deploying to.
* You have a fresh/clean instance of the server
* You have some basic knowledge of working on a UNIX server.

### Steps
* Log in to your server and ensure you are in your home directory.
* Install Puppet - [Ubuntu/Debian Install Guide] (https://docs.puppetlabs.com/guides/install_puppet/install_debian_ubuntu.html)
    * `wget http://apt.puppetlabs.com/puppetlabs-release-trusty.deb`
    * `sudo dpkg -i puppetlabs-release-trusty.deb`
    * `sudo apt-get update`
    * `sudo apt-get install puppet`
    * `puppet --version` (**To ensure you have puppet installed**)
* Install required Puppet modules
    * `sudo puppet module install willdurand/nodejs`
    * `sudo puppet module install puppetlabs/mongodb`
* Install Github and clone repositories (in the root)
    * `sudo apt-get install git`
    * `git clone https://github.com/jembi/openhim-core-js.git`
    * `git clone https://github.com/jembi/openhim-console.git`
* Execute Puppet scripts
    * `sudo puppet apply openhim-core-js/infrastructure/deployment/env/openhim-core-js.pp`
    * `sudo puppet apply openhim-console/infrastructure/deployment/env/openhim-console.pp`

If all steps were followed accordingly and no errors occurred, your OpenHIM instance should be up and running. In the root, two shell scripts will be created (**deploy-openhim-core.sh** and **deploy-openhim-console.sh**) which you can call to re-deploy the instances and to pull the latest code from the Github repository.

**Could possible have a shell script to run all these commands and setup both OpenHIM Core and Console**
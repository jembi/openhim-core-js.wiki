If you're a developer, or would just like to get the OpenHIM up and running for testing purposes, the quickest way to do so is just to fire up a Vagrant instance.

Steps
-----
* Setup [Vagrant](https://www.vagrantup.com/) on your system. Note that you'll also have to install [VirtualBox](https://www.virtualbox.org/).
* Clone the repo
 * (if necessary) `sudo apt-get install git`
 * `git clone https://github.com/jembi/openhim-core-js.git`
* Launch the instance
 * `cd openhim-core-js/infrastructure/deployment/env`
 * `vagrant up`

And that's it! Your Vagrant instance should now be up and running. You can access it by running the command `vagrant ssh`. The OpenHIM itself will be available in the `/openhim-core-js` directory.

When you're done you can dispose of the instance by running `vagrant destroy`.
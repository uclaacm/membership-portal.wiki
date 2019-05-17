### Setting up this project for Windows can be a huge pain (trust me)

# Setting up with Vagrant
We'll use Vagrant with VirtualBox to create a virtual machine to run the application. The reason why we do this is because Docker doesn't work on Windows machines (unless you have the educational version), and Docker toolbox is really old and outdated.

## Installing Vagrant
1. Go to the [download page](https://www.vagrantup.com/downloads.html) and install
2. Download the Vagrantfile [here](https://drive.google.com/file/d/16qex4tng0rmIqGxBL1cekNbuKzyfb2oB/view?usp=sharing)
3. Move the Vagrantfile to the same directory containing the 3 membership portal repos.
4. Open up the windows command line (cmd). Go into the above directory and run `vagrant up`. This might take a while the first because Vagrant needs to pull the ubuntu image and set it up.
5. Run `vagrant ssh`...you should now be inside the virtual machine!
6. Check that the 3 repos are underneath /vagrant on the virtual machine

## Running the backend
When you run `make` in the membership-portal-deployment repo, you might encounter an error saying that the node.js bindings for bcrypt can't be found. To get around this, try the following
1. Because we mount a volume (shares the filesystem with the docker container) in our docker-compose file, whatever changes you make on your host machine should be reflected in the container as well. So you should be able to run `npm rebuild bcrypt --buiild-from-source` in the membership-portal directory.
2. Try `node -e 'require("bcrypt")'`. This command should now work (returns the functions in the bcrypt module).

Occasionally, you might also get the error `/bin/sh: nodemon: not found`. In this case, try installing it globally via `yarn add global nodemon`
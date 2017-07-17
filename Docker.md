
## Using Comeonin with Docker

You need to build the comeonin app inside the docker image.
To do this, add the following line to the docker file:

    RUN cd deps/comeonin && make clean && make

You might also need to add the `_build` and `deps` directories to your `.dockerignore` file.

If you are using Vagrant, add the following line to your Vagrantfile:

    config.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: ["_build", "deps"]
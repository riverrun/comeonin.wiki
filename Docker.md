
## Using Comeonin with Docker

If you are using argon2_elixir or bcrypt_elixir, you need to build these dependencies
inside the docker image. To do this, add the following line to the docker file
(replace `argon2_elixir` with `bcrypt_elixir` if you are using bcrypt):

    RUN cd deps/argon2_elixir && make clean && make

If you are still using version 3.2, or a lower version, of Comeonin, replace
`argon2_elixir` in the above command with `comeonin`.

You might also need to add the `_build` and `deps` directories to your `.dockerignore` file.

If you are using Vagrant, add the following line to your Vagrantfile:

    config.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: ["_build", "deps"]
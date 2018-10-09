## Deploying argon2_elixir / bcrypt_elixir > v1.0

Argon2_elixir and version 1 of bcrypt_elixir use dirty schedulers. When deploying either of these, make sure that you provision more than one core. Otherwise the the dirty schedulers will not work.

## Docker

If you are using argon2_elixir or bcrypt_elixir, you need to build these dependencies
inside the docker image. To do this, add the following line to the docker file
(replace `argon2_elixir` with `bcrypt_elixir` if you are using bcrypt):

    RUN cd deps/argon2_elixir && make clean && make

If you are using an Alpine image, you might need to install `make`, `gcc` and `libc-dev` in order to compile `bcrypt_elixir`. In order to do that, use `RUN apk add --no-cache make gcc libc-dev` in your Dockerfile

You might also need to add the `_build` and `deps` directories to your `.dockerignore` file.

If you are using Vagrant, add the following line to your Vagrantfile:

    config.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: ["_build", "deps"]
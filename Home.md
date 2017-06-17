Welcome to the Comeonin wiki.

## Goals of Comeonin

* support the strongest password hashing schemes
    * Bcrypt and Pbkdf2 (sha512 version) are directly supported
    * Argon2 is maintained as a separate library
* be easy to use
* be well documented

## Problems / build issues

See the [requirements page](https://github.com/riverrun/comeonin/wiki/Requirements)
for more information.

### Build errors after upgrading Elixir / Erlang

After upgrading the Elixir / Erlang version, you may need to rebuild the Bcrypt shared object file.
To do so, run the following command (on Linux or Mac OS X):

    (cd deps/comeonin && make clean && make)

### Docker

You need to build the comeonin app inside the docker image.
To do this, add the following line to the docker file:

    RUN cd deps/comeonin && make clean && make

You might also need to add the `_build` and `deps` directories to your `.dockerignore` file.

If you are using Vagrant, add the following line to your Vagrantfile:

    config.vm.synced_folder ".", "/vagrant", type: "rsync", rsync__exclude: ["_build", "deps"]

## References / further information

[This page](https://github.com/riverrun/comeonin/wiki/References)
provides more information about research into password hashes, as well as
other relevant research.

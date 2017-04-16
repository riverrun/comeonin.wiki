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

## References / further information

[This page](https://github.com/riverrun/comeonin/wiki/References)
provides more information about research into password hashes, as well as
other relevant research.

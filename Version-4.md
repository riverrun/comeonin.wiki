There have been quite a few changes in version 4 of Comeonin. The main changes are that all
of the algorithms are now optional dependencies, there is now support for Argon2, and there are
also a few additional higher-level functions, which are intended to simplify the password checking / adding password hash code.

Changelog for version 4

* Enhancements
    * Added support for Argon2 (as an optional dependency -- argon2_elixir)
        * Argon2 is the winner of the 2015 [Password Hashing Competition](https://password-hashing.net/)
    * Added higher-level helper functions to each algorithm's module
        * These functions accept / return maps and should reduce code use when adding password hashes / checking passwords
    * Improved the statistics function in each module -- report
* Changes
    * Made all the hashing algorithms optional dependencies
    * Moved the configuration to the separate dependency libraries
    * Removed support for one-time passwords
        * This is now a separate library - OneTimePassEcto ("https://github.com/riverrun/one_time_pass_ecto")




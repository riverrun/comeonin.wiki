## Choosing an algorithm

The algorithms Argon2, Bcrypt and Pbkdf2 are currently considered to
be the strongest password hashing functions.

Argon2 is a lot newer, and this can be considered to be both an advantage
and a disadvantage. On the one hand, Argon2 benefits from more recent
research. On the other hand, Argon2 has not received the same amount
of scrutiny that Bcrypt / Pbkdf2 has.

### Argon2

Argon2 is the winner of the [Password Hashing Competition (PHC)](https://password-hashing.net).

Argon2 is a memory-hard password hashing function which can be used to hash
passwords for credential storage, key derivation, or other applications.

Being memory-hard means that it is not only computationally expensive,
but it also uses a lot of memory (which can be configured). This means
that it is much more difficult to attack Argon2 hashes using GPUs or
dedicated hardware.

More information is available at the [Argon2 reference C implementation
repository](https://github.com/P-H-C/phc-winner-argon2)

### Bcrypt

Bcrypt is a key derivation function for passwords designed by Niels Provos
and David Mazières. Bcrypt is an adaptive function, which means that it can
be configured to remain slow and resistant to brute-force attacks even as
computational power increases.

### Pbkdf2

Pbkdf2 is a password-based key derivation function
that uses a password, a variable-length salt and an iteration
count and applies a pseudorandom function to these to
produce a key.

The original implementation used SHA-1 as the pseudorandom function,
but this version uses HMAC-SHA-512, the default, or HMAC-SHA-256.

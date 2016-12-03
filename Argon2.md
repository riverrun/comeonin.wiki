Argon2 is the winner of the [Password Hashing Competition (PHC)](https://password-hashing.net).

Argon2 is a memory-hard password hashing function which can be used to hash
passwords for credential storage, key derivation, or other applications.

Argon2 has the following three variants (Argon2i is the default):

    * Argon2d - suitable for applications with no threats from side-channel
    timing attacks (eg. cryptocurrencies)
    * Argon2i - suitable for password hashing and password-based key derivation
    * Argon2id - a hybrid of Argon2d and Argon2i

Argon2i, Argon2d, and Argon2id are parametrized by:

    * A **time** cost, which defines the amount of computation realized and
    therefore the execution time, given in number of iterations
    * A **memory** cost, which defines the memory usage, given in kibibytes
    * A **parallelism** degree, which defines the number of parallel threads

More information is available at the [Argon2 reference C implementation
repository](https://github.com/P-H-C/phc-winner-argon2)

## Comparison with Bcrypt / Pbkdf2

Currently, the most popular password hashing functions are probably
Bcrypt, which was presented in 1999, and Pbkdf2 (pbkdf2_sha256 or
pbkdf2_sha512), which dates back to 2000. Both are strong password
hashing functions with no known vulnerabilities, and their algorithms
have been used and widely reviewed for over 10 years. To help you
decide whether you should use Argon2 instead, here is a brief comparison
of Bcrypt / Pbkdf2 with Argon2.

Argon2 is a lot newer, and this can be considered to be both an
advantage and a disadvantage. On the one hand, Argon2 benefits
from more recent research, and it is designed to combat the kinds
of attacks which have become more common over the past decade,
such as the use of GPUs or dedicated hardware. On the other hand,
Argon2 has not received the same amount of scrutiny that Bcrypt / Pbkdf2
has.

One of the main differences is that Argon2 is a memory-hard function,
and this means that it is designed to use a lot more memory than
Bcrypt / Pbkdf2. With Bcrypt / Pbkdf2, attackers can use GPUs to hash
several hundred / thousand passwords in parallel. This can result in
significant gains in the time it takes an attacker to crack passwords.
Argon2's memory cost means that it is a lot more difficult for attackers
to benefit from using GPUs.

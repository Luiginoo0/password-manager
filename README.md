# Password Manager 🔐

A desktop login and registration system written in **Java Swing**, focused on storing user credentials safely with **salted SHA-256 hashing**.

Passwords are never stored in plain text: each one is combined with a random salt and hashed before being saved.

## How it works

**Registration**
1. A random 16-byte salt is generated for each user with `SecureRandom`.
2. The salt is combined with the password and hashed with SHA-256, so identical passwords produce different hashes and precomputed (rainbow table) attacks don't work.
3. The record is saved to a local file, `users.txt`, as `username:salt:hash` (salt in Base64, hash in hex).

**Login**
1. The program looks up the salt stored for the given username.
2. It hashes the entered password with that salt and compares the result with the stored hash.
3. If they match, access is granted and a personal dashboard opens.

## Features

- Dark-themed Swing interface
- Immediate visual feedback for empty fields, duplicate usernames and wrong credentials
- Cryptographic logic kept separate from the GUI code

## Run

Requirements: Java 8 or newer.

```bash
cd "password manager"
javac password.java
java password
```

`users.txt` is created in the working directory on first registration.

## Limitations and possible improvements

This is a learning project. In a production system:

- a slow, dedicated password-hashing function (**bcrypt**, **scrypt**, **Argon2** or PBKDF2 with many iterations) should replace a single SHA-256 round, to make brute-force attacks much more expensive;
- credentials should be kept in a protected database rather than a plain text file;
- hashes should be compared in constant time to avoid timing attacks.

## Author

Luigi Romano — Computer Engineering

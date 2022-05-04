# Read me first!
This application is by no means 100% secure. I am trying to use the technology to achieve as much security as I know to do. If you have any security concerns, feel free to start a discussion. I would be more than happy to improve the security. There are security concerns as with all applications and I will try to disclose here as many as I can. Keep in mind it is not exhaustive.

# Authentication
The user is given an option on the signup to choose either password-less authentication or default to the master key protection.
### Master key
The master key is a combination of the master password, key file, and a random salt. This key is then stored as a hash in the master table.
### Password-less
#### WIP
Password-less authentication is using a one-time password via generating a QR code compatible with most authenticator apps.
Tested authenticator apps that work:
* Google Authenticator
* Microsoft Authenticator

# Cryptography
### Hashing
* SHA256
### Passwords protection
* AES256
### Memory protection
* ChaCha20 (TBD)
### Secrets
#### Secret keys
Secrets used for hashing and encryption are stored via keyring. [Keyring](https://pypi.org/project/keyring/) is a python library that stores credentials securely in an encrypted file. This file uses the user's account login password for encryption. Thus, the file gets unlocked when the user is logged in to the workstation.
#### Master key salt
The salt for the master key is stored in a binary file that is currently unprotected.

# Database protection
### Master table
A master table is used only for the storage of the master key hash and the e-mail address of the user.
### Credentials table
The credentials table, on the other hand, is used for storing credentials. The table is currently storing id, credential name, username, and site in plaintext. Passwords are stored encrypted.
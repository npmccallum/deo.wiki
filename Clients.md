# Disk Encryption
## Current State
Two main methods of disk encryption exist today:
1. **Block Layer**: The main benefit of this mode of encryption is simplicity of implementation. On Linux, this is LUKS and is managed by cryptsetup. It works by generating a random key used for all encryption/decryption operations and then encrypting that key by 1-8 additional keys (usually passwords run through PBKDF2) and storing the encrypted value in slots. Slots are not variable in size or number. All slots function as logical ORs: decrypting the key in any of the slots will permit access to the system.

2. **Filesystem**: The main benefits of this mode of encryption are partial disk encryption and speed. On Linux, this is currently only supported by ext4. However, other filesystems are likely to join this bandwagon (especially btrfs). Currently, ext4 encryption works by using the presence of a kernel keyring key for encryption/decryption operations. Unlike LUKS, it provides no mechanism for key storage.

## Shamir's Secret Sharing Algorithm

The [use cases](https://github.com/npmccallum/deo/wiki/New-Deo-Design) already defined require more flexibility than is provided by existing systems. In addition to the LUKS method of simple OR, we need nested OR, AND and consensus functions. The best way to provide this is to use [Shamir's Secret Sharing algorithm](https://en.wikipedia.org/wiki/Shamir's_Secret_Sharing). Let's compare LUKS' method with SSS.


# Disk Encryption
Two main methods of disk encryption exist today:

1. **Block Layer**: The main benefit of this mode of encryption is simplicity of implementation. On Linux, this is LUKS and is managed by cryptsetup. It works by generating a random key used for all encryption/decryption operations and then encrypting that key by 1-8 additional keys (usually passwords run through PBKDF2) and storing the encrypted value in slots. Slots are not variable in size or number. All slots function as logical ORs: decrypting the key in any of the slots will permit access to the system.

2. **Filesystem**: The main benefits of this mode of encryption are partial disk encryption and speed. On Linux, this is currently only supported by ext4. However, other filesystems are likely to join this bandwagon (especially btrfs). Currently, ext4 encryption works by using the presence of a kernel keyring key for encryption/decryption operations. Unlike LUKS, it provides no mechanism for key storage.

## Shamir's Secret Sharing Algorithm

The [use cases](https://github.com/npmccallum/deo/wiki/New-Deo-Design) already defined require more flexibility than is provided by existing systems. In addition to the LUKS method of simple OR, we need nested OR, AND and consensus functions. The best way to provide this is to use [Shamir's Secret Sharing algorithm](https://en.wikipedia.org/wiki/Shamir's_Secret_Sharing). Let's compare LUKS' method with SSS.

[[images/luks.png]]

Basically, each password is run through PBKDF2 and XOR'd with the main encryption key. Typing any of the passwords grants access since a correct XOR of any slot will reveal the same encryption key. Thus, `n = 1`.

[[images/sss.png]]

This image swaps out the LUKS OR with SSS. The only thing that has changed in this case is that `n` is now variable. It can be as small as 1 (in which case it functions exactly the same as the LUKS logical OR. It can be as large as the number of slots (in this case: 4), making the entire block of slots a logical AND. It can also be any number in between. For instance, if `n = 2`, then, once the second slot was unlocked, decryption could succeed.

## Plugins

Rather than doing the simple approach of simply prompting for passwords, we can also have clients implement a plugin infrastructure. Password can be one of those plugins. But with plugins we can also implement other provisioning, acquisition and rotation methods. For instance:

[[images/sss-plugins.png]]

Notice that each slot contains a SSS share XOR'd by a plugin-provided key.

* `Slot 0` contains the standard password approach used by LUKS.

* `Slot 1` contains the master backup key. This is generated at provision time and stored in the FreeIPA Vault. During a disaster recovery scenario, the password can be manually retrieved and typed into a prompt.

* `Slot 2` contains a Deo-based key. It can be automatically acquired using the Deo protocol.

* `Slot 3` contains a recursive SSS key. This can be used to create complex key policy.

## Example policy

Let's look at a complex example policy. This is a corporate laptop in a high security environment. We want a killswitch. Inside the corporate network, we want a majority of Deo servers. Outside the corporate network, we want the user to type a password. We also want a manual recovery key stored in FreeIPA Vault. This setup could look like the following:

[[images/example-policy.png]]

Notice the distinct policy requirements of each layer:
* First layer: all slots required
* Second layer: any slot required
* Third layer: at least two slots required
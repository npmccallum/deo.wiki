# New Deo Design

This page describes the new Deo design. Our first attempt worked, but several use cases emerged that were not part of our original design. Further, we came up with a better algorithmic design.

## Use Cases

1. **Automated Unlocking**: Sam has 10,000 servers. In the event of a power outage, he can't go around and type passwords for all of them to unlock the disk. He needs an automated way to unlock the disks when systems boot on his network but which does not allow decryption outside of his network. He also need a manual recovery key stored in some escrow in case the automatic system fails for some reason. Thus, he needs two keys with a logical OR such that either can be used to unlock the disk.

2. **Kill Switch**: Sheila manages encryption on company laptops. She needs a kill-switch mechanism so that she can disable devices remotely. She would also like the users to type a password when not on the secure company network. This requires three keys in a complex relationship: kill-switch AND (password OR network).

3. **Consensus Unlocking**: Karen works in a high-security facility. She would like to do something similar to Sam (above). However, she is worried that compromise of a single system could weaken security. Because of this, she would like to require m servers of a total set of n servers to be available for locking to occur. This still allows for some downtime of some servers. But so long as some number of them (m) are a available, decryption can occur.

4. **Bluetooth Proximity**: Nathaniel would like his security related phone application to only work when in proximity to a Bluetooth beacon. This requires a minimal implementation on the part of the server such that it can fit on an embedded device. Additionally, requiring a consensus based model (like Karen above) can give a strong security picture.

5. **Trusted Computing**: Christian works with Karen in the high-security facility. He is in charge of software security and he guarantees a full signature chain from EFI through the kernel. He would like full disk encryption as part of this trusted computing chain. This means that both EFI and the kernel need to know how to decrypt the disk using the above methods; or, alternatively, that the kernel needs to learn how to execute trusted userspace code.

6. **Application Persistence**: Sarah is a Postgres DBA. She wants to ensure that the database is encrypted on disk and that only the Postgres user (or process) has access to decrypt it. In particular, she does not want this system decrypted at boot for all users. She can do this today with ext4 encryption; but this is a manual process. She wants to automate this.

## Splitting up Deo

Since the client needs to support multiple unlocking relationships, including escrow, this project should be split into two components: server, which implements only the following server algorithm, and the client which supports multiple types of servers.

# The Server

Previous implementations of the server relied on two parallel X.509 stacks: one for TLS and one for decryption. This proved to be both heavy weight and conceptually difficult to deploy. A simpler algorithm is possible that provides an experience similar to SSH.

## The Algorithm

The algorithm is a simple variant of a Diffie-Hellman exchange invented by Nathaniel McCallum and Robert Relyea. The server provides a public key. The client generates a public key and completes its half of the Diffie-Hellman creating a shared encryption key. The client uses this shared encryption key to provision the encrypted data and then discards its own private key (but retains its own public key).

In order to decrypt the data, the client generates an ephemeral key used to protect the key exchange. The client sends the server's public key and the client's public key (encrypted in the ephemeral key) to the server. The server adds its own private key to the encrypted client's public key and returns it to the client. The resulting key can be manipulated by the client in order to regain the original encryption key. 

### Encryption

|      Client      |      Server        |
|------------------|--------------------|
|                  |             b = gB |
| a = gA           |                    |
| k = gAB = bA     |                    |

### Decryption

|      Client      |      Server        |
|------------------|--------------------|
| x = a + gX       |                    |
|                  | y = gAB + gXB = xB |
| k = gAB = y - bX |                    |

## Protocol
### ASN.1
```
DeoMessage ::= CHOICE {
  error   [0] DeoError,
  exc-req [1] DeoMessageExchangeRequest,
  exc-rep [2] DeoMessageExchangeReply,
  adv-req [3] DeoMessageAdvertiseRequest,
  adv-rep [4] DeoMessageAdvertiseReply,
  ...
}

DeoError ::= ENUMERATED {
  internal            (1),
  invalid-request     (2),
  unsupported-group   (3),
  unsupported-sigtype (4),
  notfound-key        (5),
  ...
}

DeoMessageExchangeRequest ::= SEQUENCE {
  group  [0] OBJECT IDENTIFIER,
  b      [1] BIT STRING,
  x      [2] BIT STRING,
  ...
}

DeoMessageExchangeReply ::= SEQUENCE {
  y      [0] BIT STRING,
  ...
}

DeoMessageAdvertiseRequest ::= SEQUENCE {
  type   [0] OBJECT IDENTIFIER,
  key    [1] DeoKey OPTIONAL,
  groups [2] SET OF OBJECT IDENTIFIER OPTIONAL,
  ...
}

DeoMessageAdvertiseReply ::= SEQUENCE {
  body   [0] DeoMessageAdvertiseReplyBody,
  r      [1] INTEGER,
  s      [2] INTEGER,
  key    [3] DeoKey OPTIONAL,
  ...
}

DeoMessageAdvertiseReplyBody ::= SEQUENCE {
  keys   [0] SET OF DeoKey,
  ...
}

DeoKey ::= SEQUENCE {
  group  [0] OBJECT IDENTIFIER,
  key    [1] BIT STRING,
  use    [2] DeoUse,
  ...
}

DeoUse ::= ENUMERATED {
  signature (1),
  exchange  (2),
  ...
}
```

### Commands
The server supports two commands as specified in the above ASN.1 section:

1. **Exchange**: In this command the client sends the value of the server's public key that the client used along with the client's `x` value. The server performs its operation and returns the `y` value. From this, the client can calculate the previously used key.

2. **Advertise**: This command allows the server to advertise its keys to the client. The client sends the type of signature requested along with either a requested key or the client's supported groups. The server returns all of its keys signed by either the requested key or by a key from one of the specified groups. In the latter case, the selected key is provided in the response. This workflow permits a Trust On First Use mode as well as secure rotation once a trusted key exists.

### Additional Considerations
#### Authentication
The server never sees any identifying information except for the IP address (which may possibly be spoofed). A simple authentication mode is possible where [SPAKE][1] is layered over top of the a and y values. In this case, clients which do not possess the password would be unable to calculate the key.

#### Push Vs. Pull
Two modes of operation will exist for the server side:

1. *Pull*: In this mode the server will run as a daemon listening on UDP port 5700. All requests would be client initiated.

2. *Push*: In this mode the server will not actively run as a daemon. Rather, a single command would connect to a client listening on TCP 5700. Once connected to the client, the client speaks first and executes the same protocol as the pull model.

[1]: http://www.di.ens.fr/~mabdalla/papers/AbPo05a-letter.pdf
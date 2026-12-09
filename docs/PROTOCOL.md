# SecureLink UDP

## Protocol
### Base
The protocol is based on UDP

### Packet Layout

| Field      | Size     | Encrypted | Description                       |
|------------|----------|-----------|-----------------------------------|
| version    | 1 B      | no (AD)   | Wire format version               |
| type       | 1 B      | no (AD)   | Message type                      |
| session_id | 4 B      | no (AD)   | Receiver's session identifier     |
| counter    | 8 B      | no (AD)   | Sequence number, used as nonce    |
| ciphertext | variable | yes       | Encrypted payload                 |
| tag        | 16 B     | -         | Poly1305 authentication tag       |

#### Ciphertext
| Field      | Size     | Encrypted | Description                       |
|------------|----------|-----------|-----------------------------------|
| message-id | 8 B | Logic Message ID |
| flags | 1 B | Indicates what flags are present. Left bits reserved and should be 0 if not used |
| reply_to \(opt\)| 8 B | The message-id of the other end that this answers to |
| content | variable | Application data (until end of plaintext) |

#### Maximum content size

1200  datagrama UDP maximum
- 14  transport header
- 16  tag
-----
1170  plaintext maximum
-  9  message_id + flags
-  8  reply_to (if present)
-----
1153  maximum content with reply_to (1161 without). For simplicity, 1153 allways.

-----

All integers are big-endian (network byte order).

These are the definitions and uses for each of them:
 - version: Major version of the protocol, following the [semantic versioning standard](https://semver.org) \(as mentioned in the [development guide](dev/README.md)\). If the version is unknown the packets should be silently dropped. This field is authenticated as associated data, so it cannot be tampered with to force a downgrade.
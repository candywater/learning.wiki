### generate GPG keys

```
$ gpg --full-generate-key
$ gpg --default-new-key-algo rsa4096 --gen-key
$ gpg --list-secret-keys --keyid-format LONG
$ gpg --armor --export 3AA5C34371567BD2
```

### generate SSH keys

```
$ ssh-keygen -t ed25519 -C "your_email@example.com"
$ ssh-keygen -y -f <your_private_key> > <your_public_key>
```

```
2021.02.18
-b bits
             Specifies the number of bits in the key to create.  For RSA keys, the minimum size is
             1024 bits and the default is 3072 bits.  Generally, 3072 bits is considered sufficient.
             DSA keys must be exactly 1024 bits as specified by FIPS 186-2.  For ECDSA keys, the -b
             flag determines the key length by selecting from one of three elliptic curve sizes:
             256, 384 or 521 bits.  Attempting to use bit lengths other than these three values for
             ECDSA keys will fail.  Ed25519 keys have a fixed length and the -b flag will be
             ignored.
```

### export gpg



```
gpg --list-secret-keys user@example.com
```
```
gpg --export-secret-keys YOUR_ID_HERE > private.key
```
```
gpg --import private.key
```
### generate GPG keys

```
$ gpg --default-new-key-algo rsa4096 --gen-key
$ gpg --list-secret-keys --keyid-format LONG
$ gpg --armor --export 3AA5C34371567BD2

$ gpg --full-generate-key
$ gpg -k --keyid-format LONG
$ gpg -K --keyid-format LONG
$ gpg --edit-key 3AA5C34371567BD2
$ gpg -a --export 3AA5C34371567BD2
$ gpg -a --export-secret-keys 3AA5C34371567BD2
```

### sign in git
```
$ git config user.signingkey <secret_long_keyid>
$ git config --global user.signingkey 3AA5C34371567BD2
$ git config --global --add commit.gpgsign true
$ git config --global gpg.program "c:/Program Files (x86)/GnuPG/bin/gpg.exe"
```

### generate SSH keys

```
$ ssh-keygen -t ed25519 -C "your_email@example.com"
$ # generate public key
$ ssh-keygen -y -f <your_private_key> > <your_public_key>
$ # pem format public
$ ssh-keygen -e -m PEM -f <your_private_key>
$ # pem format private
$ ssh-keygen -i -m PEM -f <your_private_key>
$ # get public key fingerprint 
$ ssh-keygen -lf <your_private/public_key>
$ # get private key finger print https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps#verifying-private-keys
$ openssl rsa -in PATH_TO_PEM_FILE -pubout -outform DER | openssl sha256 -binary | openssl base64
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


### delete gpg

```
gpg --delete-key key-ID
```

### kali gpg keys

[https://unix.stackexchange.com/questions/421821/invalid-signature-for-kali-linux-repositories-the-following-signatures-were-i](https://unix.stackexchange.com/questions/421821/invalid-signature-for-kali-linux-repositories-the-following-signatures-were-i)


```
wget -q -O - https://archive.kali.org/archive-key.asc | apt-key add
```

```
Add the gpg key:

gpg --keyserver hkp://keys.gnupg.net --recv-key 7D8D0BF6

Check the fingerprint:

gpg --fingerprint 7D8D0BF6

Sample output:

pub   rsa4096 2012-03-05 [SC] [expires: 2021-02-03]
      44C6 513A 8E4F B3D3 0875  F758 ED44 4FF0 7D8D 0BF6
uid           [ unknown] Kali Linux Repository <devel@kali.org>
sub   rsa4096 2012-03-05 [E] [expires: 2021-02-03]

then :

gpg -a --export 7D8D0BF6 | apt-key add -
apt update

```

## different git account
```
Host github.com-<account_one>
blabla

Host github.com-<account_two>
blabla
```

### neovim

~/.config/nvim/init.vim

### brew 

zsh git neovim

### git ssh proxy

[https://daniel.haxx.se/docs/sshproxy.html](https://daniel.haxx.se/docs/sshproxy.html)  
.ssh/config
ProxyCommand /usr/local/bin/corkscrew proxy.work.com 80 %h %p 

### npm proxy

```
$ npm -g config set proxy http://proxyserver:8080
$ npm -g config set https-proxy http://proxyserver:8080
$ npm -g config set registry http://registry.npmjs.org/
$ npm config list
```

### ssh proxy

```
Host github.com
    HostName github.com
    ProxyCommand /opt/homebrew/bin/corkscrew 127.0.0.1 1087 %h %p
    IdentityFile ~/.ssh/<your_private_key>
    User git
```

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
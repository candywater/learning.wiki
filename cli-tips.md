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
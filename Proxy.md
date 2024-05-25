# git

~/.gitconfig 
```
[http]
  proxy = socks5://localhost:8080
```
```git config --global http.proxy socks5://localhost:1080```

[https://cms-sw.github.io/tutorial-proxy.html](https://cms-sw.github.io/tutorial-proxy.html)


# pip / rubygem

set environment variables

```
set http_proxy=http://[username:password@]proxyserver:port
set https_proxy=https://[username:password@]proxyserver:port
```

[https://stackoverflow.com/questions/4418/how-do-i-update-ruby-gems-from-behind-a-proxy-isa-ntlm](https://stackoverflow.com/questions/4418/how-do-i-update-ruby-gems-from-behind-a-proxy-isa-ntlm)
[https://leifengblog.net/blog/how-to-use-pip-behind-a-proxy/](https://leifengblog.net/blog/how-to-use-pip-behind-a-proxy/)

# ssh config
```
Host xxx.com
  HostName xxx.com
  ProxyCommand corkscrew xx.xx.xx.xx:1234 %h %p
  IdentityFile ~/.xx.privatekey
  User xxx
```

# proxy terminal 
```
$ export http_proxy="http://PROXY_HOST:PROXY_PORT"
$ export https_proxy="http://PROXY_HOST:PROXY_PORT" 
$ export all_proxy="http://PROXY_HOST:PROXY_PORT" 
```

# scoop
https://github.com/ScoopInstaller/Scoop/wiki/Using-Scoop-behind-a-proxy
```
irm get.scoop.sh | iex
# You can use proxies if you have network trouble in accessing GitHub, e.g.
irm get.scoop.sh -Proxy 'http://<ip:port>' | iex
```
```
# If you want to use a proxy that isn't already configured in Internet Options
[net.webrequest]::defaultwebproxy = new-object net.webproxy "http://proxy.example.org:8080"

# If you want to use the Windows credentials of the logged-in user to authenticate with your proxy
[net.webrequest]::defaultwebproxy.credentials = [net.credentialcache]::defaultcredentials

# If you want to use other credentials (replace 'username' and 'password')
[net.webrequest]::defaultwebproxy.credentials = new-object net.networkcredential 'username', 'password'
```

```
# anonymous authentication to proxy.example.org on port 8080:
scoop config proxy proxy.example.org:8080

# or, with authentication:
scoop config proxy username:password@proxy.example.org:8080
```

## package manager

```
$ # https://github.com/pnpm/pnpm/issues/3274
$ pnpm update --config.https-proxy=http://127.0.0.1:7890 --config.proxy=http://127.0.0.1:7890
$ pnpm -C /folder/path
```
npm
```
npm config set registry https://registry.npmjs.org/

npm config set proxy="<http_proxy>"
npm config set https-proxy="<https_proxy>"

npm config delete proxy 
npm config delete https-proxy
```
yarn 
```
yarn config set registry https://registry.npmjs.org/

yarn config set proxy <http_proxy>
yarn config set https-proxy <https_proxy>

yarn config delete proxy  
yarn config delete https-proxy
```

## electron js
```
# https://github.com/electron/electron/issues/20739#issuecomment-577981558
npx cross-env ELECTRON_GET_USE_PROXY=true GLOBAL_AGENT_HTTPS_PROXY=http://localhost:3128 npm install electron
```
or
```
export ELECTRON_GET_USE_PROXY=<http_proxy>
```

## docker

https://docs.docker.com/network/proxy/
```
~/.docker/config.json
{
 "proxies": {
   "default": {
     "httpProxy": "http://host.docker.internal:3128",
     "httpsProxy": "https://proxy.example.com:3129",
     "noProxy": "*.test.example.com,.example.org,127.0.0.0/8"
   }
 }
}
```

## debian 
https://www.linuxbuzz.com/how-to-configure-proxy-for-apt-command/
```
$ sudo vi /etc/apt/apt.conf.d/proxy.conf

Acquire::http::Proxy "http://10.217.32.229:8181/";
Acquire::https::Proxy "http://10.217.32.229:8181/";
```

## wsl
https://isshiki.medium.com/wsl2-proxy-setting-2647a556c5ec

```
# WSL1
alias www='https_proxy="http://127.0.0.1:8080" http_proxy="http://127.0.0.1:8080"'

# or simply
export https_proxy="http://127.0.0.1:8080"
export http_proxy="http://127.0.0.1:8080"
```

```
# WSL2
export hostip=$(cat /etc/resolv.conf | grep nameserver | awk '{ print $2 }')
alias www="https_proxy=\"http://${hostip}:8080\" http_proxy=\"http://${hostip}:8080\""

# or set it global
export hostip=$(cat /etc/resolv.conf | grep nameserver | awk '{ print $2 }')
export https_proxy="http://${hostip}:8080" 
export http_proxy="http://${hostip}:8080"
```
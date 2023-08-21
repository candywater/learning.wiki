[https://docs.github.com/ja/github/using-git/adding-a-remote](https://docs.github.com/ja/github/using-git/adding-a-remote)

#### git add remote
```
$ git remote add origin https://github.com/user/repo.g
```

#### git change remote url
```
$ git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```
#### git remove remote
```
$ git remote rm destination
```
#### git check remote
```
$ git remote -v
> destination https://github.com/オーナー/リポジトリ.git (push)
```
#### ssh via proxy

```
Host 192.168.0.1
	HostName 192.168.0.1
  ProxyCommand /opt/homebrew/bin/corkscrew 127.0.0.1 7890 %h %p
	IdentityFile ~/.ssh/private.pem
	User candywater
```

#### ssh config
```
Host [エイリアス１]
  HostName リモートのホスト名
  User リモートユーザー
  IdentityFile /home/[user名]/.ssh/[秘密鍵]
```
https://qiita.com/kazokmr/items/754169cfa996b24fcbf5

#### ruby ssl vert
https://stackoverflow.com/questions/64038618/ssl-verification-error-when-installing-cocoapods

#### disable password on ssh server
https://www.cyberciti.biz/faq/how-to-disable-ssh-password-login-on-linux/
```
#/etc/ssh/sshd_config
ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM no
PermitRootLogin no
#PermitRootLogin prohibit-password
#sudo systemctl reload sshd
```
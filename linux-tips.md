# copy paste

xclip -selection clipboard -i $1

cat [filename] | pbcopy

vim /etc/bashrc

>>
alias pbcopy='xsel --clipboard --input'
alias pbpaste='xsel --clipboard --output'

# shell input and output

ファイル・ディスクリプター番号 |	出力先  
0 	| 標準入力  
1 	| 標準出力  
2 	| 標準エラー出力  
n 	| 任意の入出力先  

標準出力⇒ファイル1、標準エラー出力⇒ファイル2  

標準出力と標準エラー出力を別ファイルに出力してみよう。  

```
$ bash stdout_and_stderr.sh 1> stdout.log 2> stderr.log  
$ cat stdout.log  
stdout  
$ cat stderr.log  
stderr  
```

参考資料：  
- https://qiita.com/richmikan@github/items/a3803d816c196ecebff5
- 重要：https://stackoverflow.com/questions/617182/with-bash-scripting-how-can-i-suppress-all-output-from-a-command
- https://qiita.com/r_plus/items/41fb31285fb64fb4be85
- 重要：https://qiita.com/laikuaut/items/e1cc312ffc7ec2c872fc
- http://www.shioji.jp/ELUG/Debian/20030109redirect.html

# ubuntu 

```
sudo tasksel
ubuntu desktop environment switcher
```

# debian 初期設定  

- https://debgen.simplylinux.ch/  
<!-- - https://debgen.xyz/  -->  
```apt install curl wget apt-transport-https dirmngr```  
```/etc/apt/sources.list```
```
#------------------------------------------------------------------------------#
#                   OFFICIAL DEBIAN REPOS                    
#------------------------------------------------------------------------------#

###### Debian Main Repos
deb http://deb.debian.org/debian/ stable main contrib non-free
deb-src http://deb.debian.org/debian/ stable main contrib non-free

deb http://deb.debian.org/debian/ stable-updates main contrib non-free
deb-src http://deb.debian.org/debian/ stable-updates main contrib non-free

deb http://deb.debian.org/debian-security stable/updates main
deb-src http://deb.debian.org/debian-security stable/updates main

deb http://ftp.debian.org/debian stretch-backports main
deb-src http://ftp.debian.org/debian stretch-backports main
```  

```
apt install vim git zsh tree 
```


# centos 

```
yum install -y vim git zsh tree epel-release setroubleshoot
```

# debian in china

```
$ sudo apt install apt-transport-https ca-certificates
```

```
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye main contrib non-free
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye main contrib non-free
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye-updates main contrib non-free
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye-updates main contrib non-free
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye-backports main contrib non-free
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bullseye-backports main contrib non-free
deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bullseye-security main contrib non-free
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian-security bullseye-security main contrib non-free
```

### add user/delete user

>useradd is a low-level utility, Debian and Ubuntu users can use the friendlier adduser command instead.  

https://www.makeuseof.com/linux-add-user/  
https://linuxize.com/post/how-to-create-users-in-linux-using-the-useradd-command/

```
useradd xxx
passwd xxx
userdel xxx

sudo usermod -aG sudo bob
sudo usermod -aG wheel bob
```

https://www.makeuseof.com/add-user-to-sudoers/
```
adduser xxx
adduser xxx sudo
```
https://askubuntu.com/questions/335987/remove-sudo-privileges-from-a-user-without-deleting-the-user
```
sudo deluser xxx sudo
```
https://www.cyberciti.biz/faq/linux-delete-user-password/
```
passwd -d username
```

### install

```
sudo apt update
sudo apt install vim neovim git zsh emacs nginx apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release -y 
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

### hwinfo

https://opensource.com/article/19/9/linux-commands-hardware-information
```
lscpu
lsb_release -a
cat /etc/*release
neofetch
btop
htop
bpytop
```

### add debian repo
https://support.mozilla.org/en-US/kb/install-firefox-linux#w_install-firefox-deb-package-for-debian-based-distributions

```
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null

gpg -n -q --import --import-options import-show /etc/apt/keyrings/packages.mozilla.org.asc | awk '/pub/{getline; gsub(/^ +| +$/,""); if($0 == "35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3") print "\nThe key fingerprint matches ("$0").\n"; else print "\nVerification failed: the fingerprint ("$0") does not match the expected one.\n"}'

echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee -a /etc/apt/sources.list.d/mozilla.list > /dev/null

echo '
Package: *
Pin: origin packages.mozilla.org
Pin-Priority: 1000
' | sudo tee /etc/apt/preferences.d/mozilla 
```
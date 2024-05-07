### neovim

~/.config/nvim/init.vim

```
set title
set number

set tabstop=2
set shiftwidth=2
set expandtab
set softtabstop=2
set cindent
set mouse=a

set encoding=UTF-8
syntax enable
```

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

### tar

https://xtech.nikkei.com/it/article/COLUMN/20060227/230896/
```
書庫ファイルを展開する
$ tar xvf arch.tar

gzip方式で圧縮した書庫ファイルを作成する
$ tar zcvf arch.tar.gz arc_dir

bzip2方式で圧縮された書庫ファイルを展開する
$ tar jxvf arch.tar.bz2

```

### oh my zsh themes

```
ZSH_THEME_RANDOM_CANDIDATES=( "candy" "ys" "dst" "fino-time" "pmcgee" "re5et" "tjkirch")
```

### create boot usb driver
```
Linux 上でイメージを USB flash ドライブにコピーするには単に "cp" コマンドを使ってください:
cp <ファイル> <デバイス>

代わりに "dd" を使うこともできます:
dd if=<ファイル> of=<デバイス> bs=4M; sync
```

## dd format
https://how-to.fandom.com/wiki/How_to_wipe_a_hard_drive_clean_in_Linux
https://askubuntu.com/questions/215505/how-do-you-monitor-the-progress-of-dd
```
#mac diskutil list
#linux lsblk or blkid

dd if=/dev/zero of=/dev/sdX bs=1M #replace X with the target drive letter.
dd if=/dev/urandom of=/dev/sdX bs=1M #replace X with the target drive letter.
dd if=/dev/urandom of=/dev/null status=progress
```

## git 
https://stackoverflow.com/questions/65705294/git-rebase-while-maintaining-the-latest-version-of-a-file-in-one-branch

```
#! /bin/sh
git checkout <temp-tag> -- <path>
git diff-index --quiet HEAD || git commit
```
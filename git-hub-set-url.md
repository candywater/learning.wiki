[git ssh https](http://tech.nitoyon.com/ja/blog/2013/01/11/github-clone-http/)

  git remote set-url origin git@github.com:user/repo.git

  ~/.ssh/config に次の設定をすれば、SSH でも十分速くなるようです。

Host github.com
  Compression yes
  Ciphers arcfour256

---

[delete git ssh](http://qiita.com/hnakamur/items/cb04882cc69f2d1a7367)

  sshのパスフレーズのキーチェーンエントリと~/.ssh/configの設定を削除
```
sshのパスフレーズのキーチェーンエントリはもう不要なので削除します。
名前: SSH: /Users/hnakamur/.ssh/id_rsa_hnakamur_github
種類: アプリケーションパスワード
キーチェーン: ログイン
~/.ssh/configの以下の設定も消しました。
~/.ssh/config
host github.com
       User git
       Hostname github.com
       IdentityFile ~/.ssh/id_rsa_hnakamur_github
```
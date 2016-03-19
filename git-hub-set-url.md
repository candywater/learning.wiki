[git ssh https](http://tech.nitoyon.com/ja/blog/2013/01/11/github-clone-http/)

  git remote set-url origin git@github.com:user/repo.git

  ~/.ssh/config に次の設定をすれば、SSH でも十分速くなるようです。

Host github.com
  Compression yes
  Ciphers arcfour256

---

[delete git ssh](http://qiita.com/hnakamur/items/cb04882cc69f2d1a7367)
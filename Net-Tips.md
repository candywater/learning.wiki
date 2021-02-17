[https://docs.github.com/ja/github/using-git/adding-a-remote](https://docs.github.com/ja/github/using-git/adding-a-remote)

## git add remote

$ git remote add origin https://github.com/user/repo.git
# 新しいリモートの設定

$ git remote -v
# 新しいリモートの検証
> origin  https://github.com/user/repo.git (fetch)
> origin  https://github.com/user/repo.git (push)

## git change remote url
$ git remote set-url origin https://github.com/USERNAME/REPOSITORY.git

## git change remote name
$ git remote -v
# 既存のリモートを表示
> origin https://github.com/オーナー/リポジトリ.git (fetch)
> origin https://github.com/オーナー/リポジトリ.git (push)

## git remove remote

$ git remote -v
# 現在のリモートの表示
> origin  https://github.com/オーナー/リポジトリ.git (fetch)
> origin  https://github.com/オーナー/リポジトリ.git (push)
> destination  https://github.com/フォーカー/リポジトリ.git (fetch)
> destination  https://github.com/フォーカー/リポジトリ.git (push)

$ git remote rm destination
# リモートの削除
$ git remote -v
# 削除されていることの検証
> origin  https://github.com/オーナー/リポジトリ.git (fetch)
> origin  https://github.com/オーナー/リポジトリ.git (push)
$ git remote rename origin destination
# リモート名を「origin」から「destination」に変更

$ git remote -v
# リモートの新しい名前を確認
> destination https://github.com/オーナー/リポジトリ.git (fetch)
> destination https://github.com/オーナー/リポジトリ.git (push)
（追記中）
1. パッケージを最新に更新、不要なパッケージの削除、カーネルの更新。
```sh
sudo apt dist-upgrade
```

2. システムgemのupdate
```sh
gem update --system
```

3. rbenvのpull
```sh
git -C "$(brew --repo homebrew/core)" fetch --unshallow
cd /home/kabenaka/.anyenv/envs/rbenv/plugins/ruby-build && git pull && cd -
```
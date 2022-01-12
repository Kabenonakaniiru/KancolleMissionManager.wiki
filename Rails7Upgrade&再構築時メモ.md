（追記中）
1. パッケージを最新に更新、不要なパッケージの削除、カーネルの更新。
```sh
sudo apt dist-upgrade
```

2. brewのupgrade
```sh
brew upgrade
```

3. システムgemのupdate
```sh
gem update --system
```

4. rbenvのpull
```sh
git -C "$(brew --repo homebrew/core)" fetch --unshallow
cd /home/kabenaka/.anyenv/envs/rbenv/plugins/ruby-build && git pull && cd -
```


下記、再検証予定
```sh
sudo apt-get update
sudo apt dist-upgrade
brew upgrade
brew cleanup
brew upgrade
brew doctor
rbenv install --list
rbenv install 2.7.2
gem update --system
gem outdated
gem update
bundle update
```
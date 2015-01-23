# EC2 Amazon Linux + Rails + Apache + Passenger
インスタンス起動後`ssh`で`ec2-user`でログインして`root`のパスワードを設定

```bash
sudo passwd
```
`git`のインストール

```bash
yum install -y git
```
`ruby`のコンパイル用に`gcc`と`gcc-c++`をインストール。その他各種gemでxmlパースなどで必要なライブラリをインストール
```bash
yum install -y gcc gcc-c++
yum install -y openssl-devel readline-devel libxml2-devel libxslt-devel
```

`rbenv`のインストール
```bash
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv

# PATH に追加
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile

# .bash_profile に追加
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile

# 上記設定の再読み込み
$ exec $SHELL -l
```
`rbenv`のバージョン確認
```bash
rbenv --version
#=> rbenv 0.4.0-129-g7e0e85b
```
`ruby-build`のインストール
```bash
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```
インストール可能な`ruby`のリストを表示
```bash
rbenv install --list
Available versions:
  1.8.6-p383
  1.8.6-p420
  ...
  2.2.0-preview2
  2.2.0-rc1
  2.2.0   # ←現在の最新安定板
  2.3.0-dev
```
`ruby`のバージョンを指定してインストール
```bash
rbenv install -v 2.2.0
```
再読み込み
```bash
rbenv rehash
```
インストールされている`ruby`のバージョン一覧を表示
```bash
rbenv versions
# * system (set by /usr/local/rbenv/version)
#   2.2.0
```
先ほどインストールしたバージョンを使用するよう指定
```bash
rbenv global 2.2.0
```
確認
```bash
ruby -v
```

※`Amazon Linux`の場合`Ruby 2.2.0`が入らないかも
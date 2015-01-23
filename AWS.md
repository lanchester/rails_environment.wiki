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

# vagrant&VirtualBoxで開発環境構築

## vagrant&VirtualBox インストール

1. [vagrant サイト](http://www.vagrantup.com/downloads.html)から最新のインストーラーをダウンロードする。
2. [VirtualBox サイト](https://www.virtualbox.org/wiki/Downloads)から最新のインストーラーをダウンロードする。
3. vagrantとVirtualBoxのインストールを実施する。

## box(仮想マシンテンプレート)追加
1. [box取得 サイト](http://www.vagrantbox.es/)から、VirtualBox用のboxの中で任意のOSを選択し、URLをコピーする。（今回は[CentOS6.5](https://github.com/2creatives/vagrant-centos/releases/download/v6.5.1/centos65-x86_64-20131205.box)のboxを使用する)
2. コマンドプロンプトを起動し、下記コマンドを実行する。（この例では、C\：Users\username にて実施する。usernameはログインユーザー名）
```msdos-c
1) 作業ディレクトリを作成する。
> mkdir centosVM
2) 作業ディレクトリに移動する。
> cd centosVM
3) boxを追加する。1.でコピーしたURLを使ってvagrantコマンドを実行する。コマンドのフォーマットは"vagrant box add {title} {url}"で、{title}は任意の名称を設定する。
> vagrant box add centos65 https://github.com/2creatives/vagrant-centos/releases/download/v6.5.1/centos65-x86_64-20131205.box
```

## box初期化
boxを使用可能にするため、コマンドプロンプトで下記コマンドを実行する。
```msdos-c
1) 作業ディレクトリに移動する。
> cd centosVM
2) vagrantコマンドを実行する。コマンドフォーマットは"vagrant init {title}"で、{title}はbox追加時に指定した名称を設定する。
> vagrant init centos65
```

## box起動
boxを起動するため、コマンドプロンプトで下記コマンドを実行する。
```msdos-c
1) 作業ディレクトリに移動する。
> cd centosVM
2) vagrantコマンドを実行する。
> vagrant up
```

## vagrant 仮想マシンログイン
[cygwin](http://cygwin.com/install.html)を使用して、以下のコマンドを使用して仮想マシンにログインする。
```
$ cd /cygdrive/c/Users/username/centosVM
$ vagrant ssh
[vagrant@vagrant-centos65 ~]$
```
※cygwinを使用しない場合、[teraterm](http://sourceforge.jp/projects/ttssh2/releases/)や[PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/)などのsshクライアントで接続する。ログイン時の「ユーザー名/パスワード」は、「vagrant/vagrant」。
#MySQL　環境構築

前提：vagrant、CentOS、Cygwinインストール済み

## vagrantの設定ファイル編集
vagrantをインストールしたディレクトリにある「Vagrantfile」をテキストエディタで開き、private_networkのコメントを外した後、vagrantを起動する。
```
26行目付近に記載されている以下の設定を有効にするため、先頭の#を削除する。
  # config.vm.network "private_network", ip: "192.168.33.10"
  ↓
  config.vm.network "private_network", ip: "192.168.33.10"
```

## Cygwin&vagrant でCentOSにSSH接続
```
$ vagrant up
$ vagrant ssh
[vagrant@vagrant-centos65 ~]$
```

## MySQL関連のインストール
```
[vagrant@vagrant-centos65 ~]$ sudo yum install -y mysql mysql-devel mysql-server mysql-utilities
```

## MySQLの文字コード設定
```
[vagrant@vagrant-centos65 ~]$ sudo vi /etc/my.cnf

---設定ファイルに以下を追記---
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
user=mysql
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0

[mysqld_safe]
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid

[client]
default-character-set = utf8

[mysqld]
character-set-server = utf8
```

## MySQLのサービススタート
```
[vagrant@vagrant-centos65 ~]$ sudo service mysqld start
```

## OS起動時、MySQLのサービスを自動起動する設定
```
[vagrant@vagrant-centos65 ~]$ sudo chkconfig mysqld on
```


## MySQLにログイン
```
[vagrant@vagrant-centos65 ~]$ mysql -uroot
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2
Server version: 5.1.73 Source distribution

Copyright (c) 2000, 2013, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>
```

## DB作成
```
mysql> CREATE DATABASE assign;
```

## ユーザー作成
```
mysql> CREATE USER dorakucommitters IDENTIFIED BY 'dorakucommitters';
```

## ユーザー権限設定（サーバー外部からの接続）
```
mysql> grant all privileges on assign.* to dorakucommitters@"%" identified by 'dorakucommitters' with grant option;
```

## ユーザー権限設定（サーバー内部からの接続）
```
mysql> grant all privileges on assign.* to dorakucommitters@"localhost" identified by 'dorakucommitters' with grant option;

#フラッシュする
flush privileges;
```

## ユーザー権限の確認
```
mysql> select user, host from mysql.user;
+------------------+--------------------------------+
| user             | host                           |
+------------------+--------------------------------+
| dorakucommitters | %                              |
| root             | 127.0.0.1                      |
|                  | localhost                      |
| dorakucommitters | localhost                      |
| root             | localhost                      |
|                  | vagrant-centos65.vagrantup.com |
| root             | vagrant-centos65.vagrantup.com |
+------------------+--------------------------------+
```

## MySQLからログアウト
```
mysql> quit
Bye
[vagrant@vagrant-centos65 ~]$
```

## MySQLのポート開放
```
＃iptablesの設定ファイル作成
[vagrant@vagrant-centos65 ~]$ sudo vi /etc/sysconfig/iptables

---設定ファイルに以下を追記---
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -p tcp -m state --state NEW -m tcp --dport 3306 -j ACCEPT
COMMIT
```

## iptablesサービスリスタート
```
[vagrant@vagrant-centos65 ~]$ sudo service iptables restart
iptables: Setting chains to policy ACCEPT: filter          [  OK  ]
iptables: Flushing firewall rules:                         [  OK  ]
iptables: Unloading modules:                               [  OK  ]
iptables: Applying firewall rules:                         [  OK  ]
```

## iptablesの設定確認
```
[vagrant@vagrant-centos65 ~]$ sudo iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination
ACCEPT     tcp  --  anywhere             anywhere            state NEW tcp dpt:mysql

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
```

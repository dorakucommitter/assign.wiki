# 必要なアプリ

　cygwinインストーラで、

* net/openssh
* devel/git

をインストールしてください。


# ssh公開鍵・秘密鍵の生成

    $ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
    Enter file in which to save the key (/Users/you/.ssh/id_rsa): [Press enter]
    Enter passphrase (empty for no passphrase): [Type a passphrase]
    Enter same passphrase again: [Type passphrase again]

パスワードなしで鍵を生成するとgithubにcommit／pull／pushするときにパスワードを聞かれないはずです。ちなみに、

    $ ssh-keygen -p -f ~/.ssh/id_rsa

を実行すると秘密鍵のパスワードを変更できます。


# 公開鍵の登録

　githubの「Personal settings」メニューの「SSH Keys」の「Add SSH key」ボタンから公開鍵を登録します。やり方はid_rsa.pubの内容をコピー＆ペーストするだけです。

    $ cat ~/.ssh/id_rsa.pub

で表示される内容をコピペするか、Windowsの場合、

    $ clip < ~/.ssh/id_rsa.pub

でクリップボードにコピーした内容を貼り付けます。


# githubへの接続

## 秘密鍵の準備

・ssh-agentを使わない場合 その１

    $ cat id_rsa >> authorized_keys
    $ chmod.exe 600 authorized_keys

他のサーバの秘密鍵と共存できるはずですが、できない場合「その２」を試してみてください。


・ssh-agentを使わない場合 その２
authorized_keysの代わりに、以下の内容で~/.ssh/configファイルを作成します。

    Host github.com
            User git
            Port 22
            Hostname github.com
            IdentityFile ~/.ssh/id_rsa

ほかのサーバ用の秘密鍵でid_rsaが上書きされるので、適当な名前に変更すべきだと思います。

・ssh-agentを使用する場合

    $ ssh-agent -s
    $ eval $(ssh-agent -s)
    $ ssh-add ~/.ssh/id_rsa


## テスト接続

　秘密鍵の準備を終えたら、

    $ ssh -T git@github.com

を実行します。githubユーザには常識なのかもしれませんが、「git＠github.com」は固定値です。「git」の部分に自分のユーザ名を入れても意味はありません。

    Hi username! You've successfully authenticated, but GitHub does not
    # provide shell access.

が表示されれば鍵の設定は終了です。



# githubのコミット方法概略

１．github利用者のユーザ名、または、メールアドレスの登録（コミットする人どちらかの設定は必須っぽい）

    $ git config --global user.email "you@example.com"
    $ git config --global user.name "Your Name"

２．githubリポジトリのローカルコピーの作成

    $ git clone git@github.com:xxxx.git

３．ファイルの編集

４．編集ファイルのチェック

    $ git status

で表示されるファイルのうち、コミットしたいファイルが全部ではない場合、

    $ git add <file list>

で、コミットするファイルを選択します。全部の場合は、次の「git commit」に「-a」オプションを付けると「git add」コマンドを省略できます。

５．編集ファイルのコミット

    $ git commit

を実行すると、ファイル編集結果がローカルコピーのリポジトリにコミットされます。

６．githubリポジトリへの反映

    $ git push

を実行すると、ローカルコピーで行った変更をgithubに反映できます。

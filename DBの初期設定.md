flywayを使うとDBの初期設定が簡略化できます。


## ソースコードの準備

pom.xmlに下記追加。

    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-core</artifactId>
    </dependency>


./src/main/resources/db/migration/の下に「V数字__適当な文字.sql」のようなファイル名でSQL文を書いておくと、アプリが起動するときに数字の小さい方から順にSQL文を実行してくれます。たとえば、

    ./src/main/resources/db/migration/V1__sample1.sql
                                      V2__sample2.sql

のような場合、アプリ起動時にV1__sample1.sql→V2__sample2.sqlの順に、ファイルに書かれたSQL文を実行します。



### DBごとに実行されるファイルを切り替えた場合

SQLファイルを、

    ./src/main/resources/db/migration/V1__sample1(h2).sql
                                      V1__sample1(mysql).sql
                                      V2__sample2(h2).sql
                                      V2__sample2(mysql).sql

のような感じで用意して、h2とMySQLを切り替えたい場合、application.ymlのspring.datasource.platformで切り替えることができます。

    spring.datasource.platform: mysql

を設定すると、(mysql)付きのファイルが実行されて、

    spring.datasource.platform: h2

を設定すると、(h2)付きのファイルが実行されるはず。



## DB側の準備

アプリから、DBに接続してテーブル作成とかができる権限で接続できるようにしてください。

    grant all privileges on hoge.* to 'hogehoge' identified by 'hogehogehoge';

のような感じで、目的のDBに対して全権限OKのユーザを作っておけば、セキュリティ的に微妙でも、変なアクセスエラーには悩まされません。



## 使用上の注意

* flyway導入前のテーブルが存在するとエラーが出てアプリが起動できない。
* ファイル記述のSQL文を変更した場合の細かいメンテの仕方がわからない。→とりあえず、全テーブル削除して、再登録すればしのげるけど。。。
* flywayがサポートしていないSQL文は実行できないので、サーバ固有の機能とかが使えない可能性あり。
* コメントが/* -- */だった。


## メモ
flywayで使用するファイル名は「V数字__適当な文字.sql」ではなく、「Vメジャーバージョン_マイナーバージョン_適当な文字.sql」なのかな、と思うエラーログがでました。。。で、マイナーバージョンは省略可なので、Vxとファイル名の間のアンダースコアは2個なのかもしれない。。。適当なタイミングでお試ししてみます。。。
# 前準備

　JDKをインストールして、環境変数JAVA_HOMEの設定はしておいてください。どこかでNGになります。あと、JDK9だと、springの起動に失敗するかもしれないのでJDK8がよいと思います。


# [posh-gvm](https://github.com/flofreud/posh-gvm)のインストール

　PowerShellを管理者権限で実行し、

    > (new-object Net.WebClient).DownloadString('https://raw.githubusercontent.com/flofreud/posh-gvm/master/GetPoshGvm.ps1') | iex
    > Import-Module posh-gvm -Force

を実行します。セキュリティエラーが表示される場合は、

    > Set-ExecutionPolicy RemoteSigned

を実行できるようになります。ただ、セキュリティ上弱くなるので、変なスクリプトを実行しないよう気を付けましょう。
一応、

    > Set-ExecutionPolicy Restricted

で設定を戻せますが、戻すとgvmコマンドやspringコマンドが使えなくなります。セキュリティポリシーの詳細はhttp://go.microsoft.com/fwlink/?LinkID=135170 参照らしい。


# SpringBootのインストール

    > gvm install springboot
    > spring --version
    Spring CLI v1.2.4.RELEASE        << が表示されればOK

環境変数JAVA_HOMEを設定していないとspringがうまく動かないはずです。


## 動作確認

　こんな感じの内容のファイルを、とりあえず、SampleApp.javaという名前で生成し、

    @RestController
    class SampleApp
    {
        @RequestMapping("/")
        String home() {
            "Spring Works!!"
        }
    }

    > spring run SampleApp.java


を実行します。結構時間はかかりますが、その内、

      .   ____          _            __ _ _
     /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
    ( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
     \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
      '  |____| .__|_| |_|_| |_\__, | / / / /
     =========|_|==============|___/=/_/_/_/
     :: Spring Boot ::        (v1.2.4.RELEASE)

のような感じの表示が出ますので、それを確認してからブラウザで、

    http://localhost:8080/

を参照すると、「Spring Works!!」が表示されると思います。
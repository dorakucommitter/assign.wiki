# th:remove

## th:remove="all"


thymeleafでテンプレートファイルを分割し、両方のファイルを、それぞれにデザインしたい時、下記のように、どちらか一方のCSSのリンクタグに「th:remove="all"」を付けておくと、コンパイルして実行するときに、「th:remove="all"」付きのタグが削除されます。

    <link th:remove="all" rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css" />
          ^^^^^^^^^^^^^^^

thymeleafでテンプレートファイルを分割し、それぞれのデザインを静的なページとして表示を確認したい時に便利です。


## th:remove="tag"

コントローラからテンプレートに値を渡すとき、thymeleafの仕様上、何等かのHTMLタグで受ける必要があります（たぶんタグなしでは受け取れないはず）。で、特別なタグなしで値だけ受け取りたい時は、下記のように「th:remove="tag"」を利用します。

    <span th:text="${keyword}" th:remove="tag"></span>

コンパイルするとき（かどうかは微妙です）にspanタグは削除して、${keyword}で受けた値だけを表示してくれるので、ブラウザの見栄えには影響ないですが、ページのソースを見た時にタグだらけにならないというメリットがあります。

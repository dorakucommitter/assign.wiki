# CSS

1. 「src/main/resources」の下に「./static/css/」ディレクトリを作る。
2. 「src/main/resources/static/css/」の下に「style.css」を作る。
3. テンプレート(thymeleafの場合)からの参照

`<link href="/css/style.css" th:href="@{/css/style.css}" rel="stylesheet"/>`

「static」の下のサブディレクトリは作成しなかったり、「css」以外の名前でもファイルパスを適宜調整すれば参照できます。


# JavaScript

1. 「src/main/resources」の下に「./static/javascript/」ディレクトリを作る。
2. 「src/main/resources/static/javascript/」の下に「sample.js」を作る。
3. テンプレート(thymeleafの場合)からの参照

`<script type="text/javascript" src="/javascript/sample.js" th:src="@{/javascript/sample.js}"></script>`

JavaScriptもCSSと同じで、「static」の下のサブディレクトリは作成しなかったり、「javascript」以外の名前でもファイルパスを適宜調整すれば参照できます。


# CSS/JavaScript Sample

下記のサンプルを実行すると、ブラウザに結構大きい文字で「CSS/JavaScript Sample」が表示され、「JavaScript Sample」というメッセージボックスが表示されます。

### thymeleafの追加

**pom.xml**

    <dependencies>
      ・・・
      <dependency>
          <groupId>org.thymeleaf</groupId>
          <artifactId>thymeleaf-spring4</artifactId>
      </dependency>
      ・・・
    </dependencies>


### サンプルテンプレート

**src/main/resources/templates/sample.html**

    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
      <head>
        <title>CSS/JavaScript Sample</title>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />

        <link href="/css/style.css" th:href="@{/css/style.css}" rel="stylesheet"/>

      </head>
      <body>
        <p th:text="'CSS/JavaScript Sample'" />

        <!-- javascript -->
        <script type="text/javascript" src="/javascript/sample.js" th:src="@{/javascript/sample.js}"></script>

      </body>
    </html>


### コントローラ

**src/main/java/<パッケージ名>/SampleController.java**

    @Controller
    public class SampleController
    {
        @RequestMapping("/sample")
        public String sample()
        {
            return "sample";
        }
    }


### CSSファイル

**src/main/resources/static/css/style.css**

    p {
      color: #3f3f3f;
      font-size: 32pt;
      font-weight: bold;
      font-style: oblique;
                 /* 横ずれ 下ずれ ぼかし 色 */
      text-shadow: 1px 1px 3px #333;
      background-color: #f7f7f7;
      border-radius: 2px;
      box-shadow: 1px 2px 2px rgba(0, 0, 0, 1);
      margin: 0px 0px 8px 0px;
                 /* 上 右 下 左 */
      padding: 24px 12px 4px 24px;
    }


### JavaScriptファイル

**src/main/resources/static/javascript/sample.css**

    window.onload = function() {
      confirm("JavaScript Sample");
    };



　下記のファイル配置で、それぞれのファイルの内容のファイルを作成し、

    $ spring run SampleController.java

を実行すると、テンプレートファイルの内容にコントローラで指定したパラメータをセットしてブラウザに返してくれます。

### ファイルパス

    SampleController.java
    templates/
        index.html


### SampleController.java

    @Grab("thymeleaf-spring4")
    @Controller
    public class SampleController
    {
        @RequestMapping("/")
        @ResponseBody
        public def home(ModelAndView mv)
        {
            mv.setViewName("index");
            /* ControllerからViewにパラメータを送る。*/
            mv.addObject("message", "test parameter");
        }
    }


### templates/index.html

    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head>
        <title>thymeleaf sample</title>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    </head>
    <body>
        <h1>thymeleaf sample</h1>
        <p th:text="${message}" />
    </body>
    </html>


# 解説のようなもの

- とりあえず、コントローラファイルの拡張子はなんでもいいっぽい。
- あと、ファイル名とコントローラ名は違ってもよさげ。
- 「@Grab」はGroovyモジュールをロードするための宣言で、「import」みたいなものらしい。
- 「mv.setViewName("index")」では、「templates」ディレクトリ配下の「index.html」を参照する決まりらしい（どこかでディレクト名は変更できそうな気がするけど）。

# Mavenの準備作業

とりあえずテンプレートエンジンでthymeleafを使用するためにpom.xmlに下記を追加する。

    <dependencies>
      ・・・
      <dependency>
          <groupId>org.thymeleaf</groupId>
          <artifactId>thymeleaf-spring4</artifactId>
      </dependency>
      ・・・
    </dependencies>



# サンプルプログラム

### テンプレート

**src/main/resources/templates/index.html**

    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head>
        <title>thymeleaf sample</title>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    </head>
    <body>
        <p th:text="${msg}" />
        <form method="POST" action="/">
            <input type="text" name="txt1" th:value="${val}" />
            <input type="submit" value="送信" />
        </form>
    </body>
    </html>



### コントローラ

**src/main/java/<パッケージ名>/SampleController.java**

    @Controller
    public class SampleController
    {
        @RequestMapping("/")
        public String index(Model model)
        {
            model.addAttribute("msg", "テキトーな文字を入力してください。");
            model.addAttribute("val", "");
            return "index";
        }

        @RequestMapping(value="/", method=RequestMethod.POST)
        public String indexPosted(
            @RequestParam("txt1") String txt1,
            Model model
        ) {
            model.addAttribute("msg", "入力された値:" + txt1);
            model.addAttribute("val", txt1);
            return "index";
        }
    /*
     * ModelAndViewを使いたいときは上記のコードをコメントor削除して
     * 下記のコードを有効にする。
     */
    /*
        @RequestMapping("/")
        public ModelAndView index(ModelAndView mv)
        {
            mv.setViewName("index");
            mv.addObject("msg", "テキトーな文字を入力してください。");
            mv.addObject("val", "");
            return mv;
        }

        @RequestMapping(value="/", method=RequestMethod.POST)
        public ModelAndView indexPosted(
            @RequestParam("txt1") String txt1,
            ModelAndView mv
        ) {
            mv.setViewName("index");
            mv.addObject("msg", "入力された値:" + txt1);
            mv.addObject("val", txt1);
            return mv;
        }

14行目(37行目)のような方法でテキストボックスtxt1に入力された値を取得します。入力項目が多くなると関数引数が膨大になってしまうので、もう少し賢いパラメータの取得方法があるはず．．．

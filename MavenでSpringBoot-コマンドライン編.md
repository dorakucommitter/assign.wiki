# 事前準備

* JDKのインストール
* 環境変数JAVA_HOMEの設定
    `例： JAVA_HOME  C:\Program Files\Java\jdk1.8.0_45`
* 環境変数PATHの設定
    `例: PATH       ;%JAVA_HOME%\bin`


# Mavenのインストール

1. Apache Mavenの公式サイトからバイナリファイルをダウンロードする。
2. apache-maven-3.3.3-bin.zipを適当なパスに展開。
ここでは、「C:\maven」
3. 環境変数PATHに「C:\maven\bin」を追加。
4. Windows再起動後、コマンドプロンプトで「mvn --version」が正しく実行できればインストール完了です。


# SpringBoot起動までの流れ

    > cd 適当なフォルダ
    > mvn archetype:generate

何やらさまざまなモジュールを集めてくれます。結構長いです。そのあと、プロジェクト情報に関していくつか設定を聞かれます。


1. Choose a number or apply filter
`よくわからないのでデフォルト値を採用。`

2. Choose org.apache.maven.archetypes:maven-archetype-quickstart version:
`特にこだわりが無ければデフォルトの「6」を選択で良いと思います。`

3. Define value for property 'groupId': :
`プロジェクトが所属するグループ名をFQDNライクな書式で指定します。ここで指定した値がJavaのパッケージ名のデフォルト値になります。`

4. Define value for property 'artifactId': :
`「アーティファクトID」はプロジェクト名に相当するものらしいです。`

5. Define value for property 'version': 1.0-SNAPSHOT: :
`こだわりが無ければ特に変更する必要ないっぽい。`

6. Define value for property 'package': maven.springboot: :
`「maven.springboot」はグループIDで設定した値です。特にこだわりが無ければグループIDと同じで良いと思いはずです（後で変更しようとするとちょっと苦労しそう）。`

8. Y: :
`プロジェクトを作成するかどうかの最終確認みたいなものです。ここでEnterキーを押すとプロジェクトが作成されます。`


「mvn archetype:generate」の実行が無事完了すると、カレントフォルダに、

    ./src
    ./pom.xml

ができているはずです。


# SpringBoot用のpom.xml

pom.xmlはプロジェクトで使用するパッケージやプラグインを指定するファイルです。とりあえず、Spring Bootを使用するために下記の追加が必要なようです。


    *** pom.xml.origin      2015-07-04 22:22:29.193707800 +0900
    --- pom.xml     2015-07-04 22:22:08.661862900 +0900
    ***************
    *** 10,25 ****
    --- 10,54 ----
        <name>sample</name>
        <url>http://maven.apache.org</url>

    +   <parent>
    +     <groupId>org.springframework.boot</groupId>
    +     <artifactId>spring-boot-starter-parent</artifactId>
    +     <version>1.2.4.RELEASE</version>
    +     <relativePath />
    +   </parent>
    +
        <properties>
          <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    +     <start-class>maven.springboot.App</start-class>
    +     <java.version>1.8</java.version>
        </properties>

        <dependencies>
          <dependency>
    +       <groupId>org.springframework.boot</groupId>
    +       <artifactId>spring-boot-starter-web</artifactId>
    +     </dependency>
    +     <dependency>
    +       <groupId>org.springframework.boot</groupId>
    +       <artifactId>spring-boot-starter-test</artifactId>
    +       <scope>test</scope>
    +     </dependency>
    +     <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>3.8.1</version>
            <scope>test</scope>
          </dependency>
        </dependencies>
    +
    +   <build>
    +     <plugins>
    +       <plugin>
    +         <groupId>org.springframework.boot</groupId>
    +         <artifactId>spring-boot-maven-plugin</artifactId>
    +         <version>1.2.4.RELEASE</version>
    +       </plugin>
    +     </plugins>
    +   </build>
    +
      </project>


pom.xmlの編集が終わった後、pom.xmlファイル格納されているフォルダで、

    > mvn package

を実行して、エラーが出ないことを確認し、

    > mvn spring-boot:run

を実行すると、最後の方に「Hello World!」が表示されていると思います。



# サンプルの準備

App.javaを以下のように編集します。ちなみに、App.javaのパスは、「src/main/java/<package>/App.java」になります。


    *** App.java.origin       2015-07-04 21:04:22.381599400 +0900
    --- App.java    2015-07-04 21:05:55.120898900 +0900
    ***************
    *** 1,13 ****
      package maven.springboot;

    ! /**
    !  * Hello world!
    !  *
    !  */
      public class App
      {
          public static void main( String[] args )
          {
    !         System.out.println( "Hello World!" );
          }
      }
    --- 1,13 ----
      package maven.springboot;

    ! import org.springframework.boot.SpringApplication;
    ! import org.springframework.boot.autoconfigure.SpringBootApplication;
    !
    ! @SpringBootApplication
      public class App
      {
          public static void main( String[] args )
          {
    !         SpringApplication.run(App.class, args);
          }
      }


で、PublicController.javaを下記のような内容で保存します。


    package maven.springboot;

    import org.springframework.web.bind.annotation.RequestMapping;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class PublicController
    {
        @RequestMapping("/")
        public String index() {
            return "Spring Boot Sample";
        }
    }


この後、pom.xmlが格納されているフォルダで、

    > mvn spring-boot:run

を実行するとSpring Bootの起動ログが流れ、ブラウザで、

    http://localhost:8080

にアクセスすると「Spring Boot Sample for Maben」が表示されるはずです。
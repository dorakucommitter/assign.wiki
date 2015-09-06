　Spring Data JPAを使用すると、DB製品の違いを意識せずにデータの登録・更新・削除ができます。とりあえず、DBへの接続方法はさておいて、DBにデータの登録、更新、削除だけ実装します。
(内部ではメモリ上にテーブルを用意して登録・更新・削除を実行するらしいです。)

# pom.xmlの追加内容

　Eclipseで新規mavenプロジェクトを作成し、下記diffの「+」のところを追加します。

    diff --git a/pom.xml b/pom.xml
    index 4cd85e7..843943d 100755
    --- a/pom.xml
    +++ b/pom.xml
    @@ -14,12 +14,43 @@
         <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       </properties>
     
    +  <parent>
    +    <groupId>org.springframework.boot</groupId>
    +    <artifactId>spring-boot-starter-parent</artifactId>
    +    <version>1.2.5.RELEASE</version>
    +    <relativePath />
    +  </parent>
    +
       <dependencies>
         <dependency>
    +      <groupId>org.springframework.boot</groupId>
    +      <artifactId>spring-boot-starter-data-jpa</artifactId>
    +    </dependency>
    +    <dependency>
    +      <groupId>com.h2database</groupId>
    +      <artifactId>h2</artifactId>
    +    </dependency>
    +    <dependency>
    +      <groupId>org.projectlombok</groupId>
    +      <artifactId>lombok</artifactId>
    +      <version>1.14.0</version>
    +      <scope>provided</scope>
    +    </dependency>
    +
    +    <dependency>
           <groupId>junit</groupId>
           <artifactId>junit</artifactId>
           <version>3.8.1</version>
           <scope>test</scope>
         </dependency>
       </dependencies>
    +
    +  <build>
    +    <plugins>
    +      <plugin>
    +        <groupId>org.springframework.boot</groupId>
    +        <artifactId>spring-boot-maven-plugin</artifactId>
    +      </plugin>
    +    </plugins>
    +  </build>
     </project>


# application.yml

　通常はDBへの接続情報を記述しますが、今回はスルーです。


# 用意するファイル

　一般的にSpring Data JPAでは下記の要領でDBアクセスをするらしいです。

1. `FQCN.domain.<table name>.java`にDBのカラム情報に対応したjavaコードを記述します。
2. `FQCN.repository.<table name>Repository.java`でJPQL(JPA用のSQLライクなクエリ)やSQLでデータベースの操作方法を記述します。
3. `FQCN.service.<table name>Service.java`でDBに登録するデータやDBから読みだしたデータを加工します。
4. コントローラからはserviceを通してDBにアクセスする。


# サンプルプログラム

　今回はコントローラも使用しないので、上記3、4は省略で、1、2だけ実装します。一応、下記のSQL文のようなテーブルを想定しています。

    CREATE TABLE IF NOT EXISTS Person (
      id INT NOT NULL AUTO_INCREMENT,
      name VARCHAR(45) NOT NULL,
      age INT NOT NULL,
      gender VARCHAR(45) NULL,
      PRIMARY KEY (id)
    );


**sample.jpa.domain.Person.java**

    package sample.jpa.domain;

    import javax.persistence.Column;
    import javax.persistence.Entity;
    import javax.persistence.GeneratedValue;
    import javax.persistence.Id;
    import javax.persistence.Table;

    import lombok.AllArgsConstructor;
    import lombok.Data;
    import lombok.NoArgsConstructor;

    @Entity
    @Table(name = "person")
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public class Person
    {
        @Id
        @GeneratedValue
        private Integer id;

        @Column(nullable = false)
        private String name;

        @Column(nullable = false)
        private Integer age;

        @Column(nullable = true)
        private String gender;

        public Person()
        {
        }

        public Person(String name, int age, String gender)
        {
            this.name = name;
            this.age = age;
            this.gender = gender;
        }

        public Integer getId()
        {
            return this.id;
        }

        public void setAge(int age)
        {
            this.age = age;
        }

        @Override
        public String toString()
        {
            return "Persion: id=" + this.id
                    + " name=" + this.name
                    + " age=" + this.age
                    + " gender=" + this.gender;
        }
    }

　getterとsetterはすべての変数に対して作成すべきですが、今回は使用するものだけ実装しています。アノテーションについては、私もよく分かっていないので解説は省略です。工学社から出版されている「はじめてのSpring Boot」の解説ではgetter、setterを省略しても実行できるらしいはずなのですが、Eclipseがご機嫌斜めなので、省略できないらしいです。この辺は、深く考えないことにしています。


**sample.jpa.repository.PersonRepository.java**

    package sample.jpa.repository;

    import org.springframework.data.jpa.repository.JpaRepository;

    import sample.jpa.domain.Person;

    public interface PersonRepository extends JpaRepository<Person, Integer>
    {

    }

　中身は何も書いていませんがJpaRepositoryを継承することで、fineOne、findAll、save、deleteの4メソッドが使用できます。


**sample.jpa.App.java**

    package sample.jpa;

    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.boot.CommandLineRunner;
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
    import org.springframework.context.annotation.ComponentScan;

    import sample.jpa.domain.Person;
    import sample.jpa.repository.PersonRepository;

    @EnableAutoConfiguration
    @ComponentScan
    public class App implements CommandLineRunner
    {
        @Autowired
        PersonRepository personRepository;

        public void run(String... strings) throws Exception
        {
            /* データの追加 */;
            Person person1 = this.personRepository.save(new Person("user1", 30, "male"));
            Person person2 = this.personRepository.save(new Person("user2", 31, "male"));
            Person person3 = this.personRepository.save(new Person("user3", 32, "female"));
            Person person4 = this.personRepository.save(new Person("user4", 256, "secret"));
            /* 登録情報の確認 */
            System.out.println("DB登録結果確認");
            personRepository.findAll().forEach(p -> System.out.println(p.toString()));


            /* 登録情報の変更 */
            person3.setAge(40);
            this.personRepository.save(person3);
            /* 登録情報変更の確認 */
            System.out.println("DB登録変更結果確認");
            personRepository.findAll().forEach(p -> System.out.println(p.toString()));


            /* 登録情報の削除 */
            this.personRepository.delete(person2.getId());
            /* 登録情報削除の確認 */
            System.out.println("DB登録削除結果確認");
            personRepository.findAll().forEach(p -> System.out.println(p.toString()));
        }

        public static void main( String[] args )
        {
            SpringApplication.run(App.class, args);
        }
    }

* 22～25行目でPersonオブジェクトに相当するデータを4件登録し、27行目で結果を確認します。
* 32行目でperson3のageを変更して33行目で登録情報を更新、36行目で結果を確認します。
* 40行目でperson2のID指定でperson2の登録削除を実行し、43行目で結果を確認します。


　これをコンパイルして実行すると、

    DB登録結果確認
    Persion: id=1 name=user1 age=30 gender=male
    Persion: id=2 name=user2 age=31 gender=male
    Persion: id=3 name=user3 age=32 gender=female
    Persion: id=4 name=user4 age=256 gender=secret
    DB登録変更結果確認
    Persion: id=1 name=user1 age=30 gender=male
    Persion: id=2 name=user2 age=31 gender=male
    Persion: id=3 name=user3 age=40 gender=female    << ageが32→40に変わる
    Persion: id=4 name=user4 age=256 gender=secret
    DB登録削除結果確認
    Persion: id=1 name=user1 age=30 gender=male
    Persion: id=3 name=user3 age=40 gender=female    << User2が登録抹消
    Persion: id=4 name=user4 age=256 gender=secret

のような結果が得られるはず。
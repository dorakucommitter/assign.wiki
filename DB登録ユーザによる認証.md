流れとしては、

1. フォームから入力されたユーザ名に従ってEmployeeRepositoryでDB検索。
2. EmployeeRepositoryで取得したエントリ情報を元にLoginEmployeeDetailsで当該ユーザの権限を設定。
3. LoginEmployeeDetailsServiceを経由して、SpringBootが提供する認証の仕組みで認証する。

ような感じだと思っています（詳細はだいぶ違っていると思いますが、なんとなくのイメージ）。


## 関連ファイルの処理

### src/main/java/com/dorakucommitters/assign/repository/EmployeeRepository.java

    @Query("SELECT x FROM Employee x WHERE x.user_id = :username")
    List<Employee> findOnebyLoginId(@Param("username")String username);
                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

「@Param("username")String username」のところで、ログインフォームのusernameという名前のテキストボックスに入力された文字列をString型のusernameに格納してくれます。で、@Queryで書かれているJPQLでDBからデータを取得します。関数名はfindOneと言っていますが、同一user_idのエントリが複数存在するDBだと、複数のエントリがヒットします。



### src/main/java/com/dorakucommitters/assign/service/LoginEmployeeDetailsService.java

    package com.dorakucommitters.assign.service;
    
    import java.util.List;
    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.security.core.userdetails.UserDetails;
    import org.springframework.security.core.userdetails.UserDetailsService;
    import org.springframework.security.core.userdetails.UsernameNotFoundException;
    import org.springframework.stereotype.Service;
    import com.dorakucommitters.assign.domain.Employee;
    import com.dorakucommitters.assign.repository.EmployeeRepository;
    
    @Service
    public class LoginEmployeeDetailsService implements UserDetailsService
    {
        @Autowired
        EmployeeRepository employeeRepository;
    
        @Override
        public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException
        {
            List<Employee> employees = this.employeeRepository.findOnebyLoginId(username);
            if ((employees == null) || (employees.isEmpty() || (employees.size() > 1))
            ) {
                throw new UsernameNotFoundException("The requested user is not found.");
            }
            return new LoginEmployeeDetails(employees.get(0));
        }
    }

ユニークなデータで検索しているので、DBから取得したデータが複数あった場合はエラーとしています。データが1個の場合は、LoginEmployeeDetailsで当該ユーザの権限を設定します。



### src/main/java/com/dorakucommitters/assign/service/LoginEmployeeDetails.java

    package com.dorakucommitters.assign.service;
    
    import org.springframework.security.core.authority.AuthorityUtils;
    import com.dorakucommitters.assign.domain.Employee;
    import lombok.Data;
    
    @Data
    public class LoginEmployeeDetails extends org.springframework.security.core.userdetails.User
    {
        private final Employee employee;
    
        public LoginEmployeeDetails(Employee employee)
        {
            super(employee.getName(), employee.getPassword(),
                    AuthorityUtils.createAuthorityList("ROLE_USER"));
            this.employee = employee;
        }
    
        public Employee getEmployee()
        {
            return this.employee;
        }
    }

コンストラクタのところで権限をセットします。たまに、詳細データが欲しいときがあるので、getXXXで当該employeeオブジェクトそのものを取得できるようにしておきます。



### src/main/java/com/dorakucommitters/assign/SecurityConfig.java

    @Configuration
    protected static class AuthenticationConfiguration extends GlobalAuthenticationConfigurerAdapter {
    
        @Autowired
        LoginEmployeeDetailsService employeeDetailsService;
    
        @Bean
        PasswordEncoder passwordEncoder() {
            return new BCryptPasswordEncoder();
        }
    
        @Override
        public void init(AuthenticationManagerBuilder auth) throws Exception {
            auth.userDetailsService(this.employeeDetailsService)
                .passwordEncoder(passwordEncoder());
        }
    }

「passwordEncoder」のところで、DBに保存されているパスワードを検証する時の暗号化方式を設定ます。なんとなく、init文のpasswordEncoderの引数に素で書いてもいいような気がしました。。。で、initのところでLoginEmployeeDetailsServiceで認証するように指定しているんだと思います。

肝心の認証処理をどこでどーやっているのかがよく分かっていないので、LoginEmployeeDetails.javaとLoginEmployeeDetailsService.javaは、そーいうおまじないなんだと思っています。。。


## BCrypt形式のパスワード文字列の生成方法

    PasswordEncoder passwdEncoder = new BCryptPasswordEncoder();
    System.out.println(passwdEncoder.encode("password"));

のような感じでBCrypt形式のパスワードを生成します。
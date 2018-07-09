## 二、装配bean
### 1.自动化装配
@Component注解的类都会创建为bean
~~~
@Component
public class SgtPeppers implements CompactDisc {
    private String title="AAA";
    private String artist="";

    @Override
    public void paly() {
        System.out.println("name"+title);

    }
}
~~~

添加一行@ComponentScan注解就能创建无数个bean
~~~
@ComponentScan
public class CDPlayerConfig {

}
~~~
为bean命名
~~~
@Component("lonely")
//或者
@Named("lonely")
~~~

~~~
@ComponentScan(basePackages="soundsstem")
~~~
自动装配
~~~
@Autowired
//或者
@Inject
~~~
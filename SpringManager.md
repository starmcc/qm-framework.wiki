# Spring管理器

在日常开发中，没有给Spring管理的类中，我们需要获取spring IOC容器中管理的对象，而QmSpringManager就对这一需求进行了友好的实现。

在使用前我们需要在标注了`@SpringBootApplication`的类中使用`@Import`导入`QmSpringManager`。



## 导入

```java
@SpringBootApplication
@Import({
        QmFrameworkApplication.class,
        QmSpringManager.class
})
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

}
```



> 导入后，我们在启动时看到如下日志信息表示导入成功

```
※※※※※※QmSpringManager设置ApplicationContext成功※※※※※※
```



## 使用

> 在任何场合中，我们都可以使用该方法获取我们所需的Bean。
>
> 在一些特殊的地方我们需要注意：请时刻留意你调用时，是否在工具初始化之前。在这个方面我已头疼已久，后期会进行一些优化。

```java
public void test (){
    UserService userService = QmSecurityManager.getBean(UserService.class);
    userService.xxxxxx
}
```


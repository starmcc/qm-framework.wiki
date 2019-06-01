# 全局异常捕获

## @Import导入

> 使用该方法时，我们需要引入该依赖。`QmExceptionHandler`

```java
@Import({
    QmFrameworkApplication.class,
    QmExceptionHandler.class
})
```

> 引入该类后，当我们的服务出现异常时，返回给前端的信息将会变成如下样式。

```
{
    "value": {
        "msg": "服务器开小猜啦",
        "code": 500,
        "data": null,
        "responseTime": 1559378488942
    }
}
```



## 源码

```java
@ControllerAdvice
@Controller
@RequestMapping(value = "/error")
public class QmExceptionHandler extends QmController {

    private static final Logger LOG = LoggerFactory.getLogger(QmExceptionHandler.class);

    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    @ResponseBody
    public String httpRequestMethodNotSupportedException(HttpServletResponse response,
                                                         Exception e) {
        LOG.info("请求方式错误,请核实请求方式 `GET` and `POST`");
        response.setStatus(200);
        return super.sendJSON(QmCode._405);
    }

    @ExceptionHandler(QmParamNullException.class)
    @ResponseBody
    public String qmParamNullException(HttpServletResponse response,
                                       Exception e) {
        LOG.info("缺少某些请求参数,请核实请求参数是否正确!");
        e.printStackTrace();
        response.setStatus(200);
        return super.sendJSON(QmCode._100);
    }

    @ExceptionHandler(QmParamErrorException.class)
    @ResponseBody
    public String qmParamErrorException(HttpServletResponse response,
                                        Exception e) {
        LOG.info("请求参数错误,请核实请求参数是否正确!");
        response.setStatus(200);
        return super.sendJSON(QmCode._101);
    }

    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    @ResponseBody
    public String httpMediaTypeNotSupportedException(HttpServletResponse response,
                                                     Exception e) {
        response.setStatus(200);
        return super.sendJSON(QmCode._415);
    }


    @ExceptionHandler(NoHandlerFoundException.class)
    @ResponseStatus(value = HttpStatus.NOT_FOUND)
    @ResponseBody
    public String notFoundPage404(HttpServletResponse response,
                                  Exception e) throws IOException {
        LOG.info("请求地址错误,请核实请求地址是否正确!");
        response.setStatus(200);
        return super.sendJSON(QmCode._404);
    }


    @ExceptionHandler(Exception.class)
    @ResponseBody
    public String defaultException(HttpServletResponse response, Exception e) throws IOException {
        LOG.info("服务器遇到了错误,请检查相关问题!");
        e.printStackTrace();
        response.setStatus(200);
        return super.sendJSON(QmCode._500);
    }

}
```



## 说明

您可以清晰的看到，它使用了`@ControllerAdvice`和`@Controller`来标注该类为功能型类。

而我们在这里捕获了`/error`，使所有发生异常的情况都可以在该类进行捕捉。

在每个方法头部标注`@ExceptionHandler`可以对指定的异常进行捕获。
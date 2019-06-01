## Controller

### 请求参数注解@QmBody

> 该注解为前端传递`body`的`json`数据时进行截获，并对类型进行自动转换。
>
> 注解和`RequestBody`的特性相似。

现在我们的`Controller`是这样的。

```java
@PostMapping("/demo2")
public String demo2 (@QmBody String testParams) {
    return super.sendJSON(QmCode._1,testParams);
}
```

前端传递参数示例

```json
{
    "value":{
        "testParms":"内容"
    }
}
```

> 注解属性

```Java
/**
* 是否必须传递的参数
*/
boolean required() default true;

/**
* 当value的值或者参数名不匹配时，是否允许解析最外层属性到该对象
*/
boolean parseAllFields() default true;

/**
* 参数json中的别名key
*/
String value() default "";
```



### 继承QmController

> 一般我们返回给前端数据时，需要固定的`json`格式。而这些`QmController`已经帮助实现了。

> 该类提供了以下共同使用的属性和方法

- sendJSON(.....);
  - 该方法提供了三个重载方法，方便调用。

> 源码是这样的

```java
public class QmController {

    /**
     * 接口回调方法
     *
     * @param code QmCode
     * @return
     */
    public String sendJSON(QmCode code) {
        Map<String, Object> responseMap = new HashMap<>(16);
        responseMap.put("code", code.getCode());
        responseMap.put("msg", QmCode.getMsg(code));
        responseMap.put("data", null);
        responseMap.put("responseTime", new Date());
        return this.parseJsonToResponse(responseMap);
    }

    /**
     * 接口回调方法
     *
     * @param code QmCode
     * @param data 传递数据
     * @return
     */
    public String sendJSON(QmCode code, Object data) {
        Map<String, Object> responseMap = new HashMap<>(16);
        responseMap.put("code", code.getCode());
        responseMap.put("msg", QmCode.getMsg(code));
        responseMap.put("data", data);
        responseMap.put("responseTime", new Date());
        return this.parseJsonToResponse(responseMap);
    }

    /**
     * 接口回调方法
     *
     * @param code QmCode
     * @param msg  自定义消息
     * @param data 传递数据
     * @return
     */
    public String sendJSON(QmCode code, String msg, Object data) {
        Map<String, Object> responseMap = new HashMap<>(16);
        responseMap.put("code", code.getCode());
        responseMap.put("msg", msg);
        responseMap.put("data", data);
        responseMap.put("responseTime", new Date());
        return this.parseJsonToResponse(responseMap);
    }

    /**
     * 解析请求json字符串
     *
     * @param value
     * @return
     */
    public String parseRequestJson(String value) {
        JSONObject jsonObject = JSONObject.parseObject(value);
        String json = jsonObject.getString(QmFrameConstants.REQUEST_DATA_KEY);
        if (QmFrameConstants.AES_START) {
            try {
                json = AesTools.decryptAES(json);
            } catch (Exception e) {
                e.printStackTrace();
                return null;
            }
        }
        return json;
    }

    /**
     * 转换json
     *
     * @param responseMap
     * @return
     */
    private String parseJsonToResponse(Map<String, Object> responseMap) {
        //SerializerFeature.WriteMapNullValue设置后,返回Bean时字段为空时默认返回null
        String value = JSONObject.toJSONString(responseMap, SerializerFeature.WriteMapNullValue);
        value = StringEscapeUtils.unescapeJava(value);
        try {
            if (QmFrameConstants.AES_START) {
                value = AesTools.encryptAES(value);
                Map<String, String> resMap = new HashMap<>(16);
                resMap.put(QmFrameConstants.RESPONSE_DATA_KEY, value);
                return StringEscapeUtils.unescapeJava(JSONObject.toJSONString(resMap, SerializerFeature.WriteMapNullValue));
            }
        } catch (Exception e) {
            throw new QmFrameException("加密失败", e);
        }
        Map<String, Map<String, Object>> resMap = new HashMap<>(16);
        resMap.put(QmFrameConstants.RESPONSE_DATA_KEY, responseMap);
        return JSONObject.toJSONString(resMap, SerializerFeature.WriteMapNullValue);
    }
}
```

### 状态码枚举类源码

> 在调用`QmController`时，我们需要给予send方法中的参数一个枚举QmCode。
>
> 它封装了我们规定的一套状态码规范。
>
> 具体源码如下：

```java
public enum QmCode {
    /**
     * 成功
     */
    _1(1, "操作成功", "Success"),
    /**
     * 失败
     */
    _2(2, "操作失败", "Defeated"),
    /**
     * 未定义消息
     */
    _3(3, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _4(4, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _5(5, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _6(6, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _7(7, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _8(8, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _9(9, "未定义消息", "Undefined message"),
    /**
     * 未定义消息
     */
    _10(10, "未定义消息", "Undefined message"),
    /**
     * 参数提供不完整
     */
    _100(100, "参数提供不完整", "Parameter is incomplete"),
    /**
     * 参数错误
     */
    _101(101, "参数错误", "Parameter error"),
    /**
     * 版本号未通过
     */
    _102(102, "未通过版本校验", "Version validation failed"),
    /**
     * 未登录/登录过期/请求ip校验失败
     */
    _103(103, "登录状态已失效", "Login not in"),
    /**
     * 权限不足，拒绝访问
     */
    _104(104, "无访问权限", "Permission denied"),
    /**
     * 您的账号已在其他地方登录!
     */
    _105(105,"您的账号已在其他地方登录!","Your account has been logged in elsewhere"),
    /**
     * 请求404,找不到资源
     */
    _404(404, "资源丢失啦", "Can't find resources"),
    /**
     * 请求405,请求类型错误POST or GET
     */
    _405(405, "请求方式错误", "Wrong request mode"),
    /**
     * 请求415,不支持的媒体类型
     */
    _415(415, "不支持的媒体类型", "Unsupported media types"),
    /**
     * 服务器错误
     */
    _500(500, "服务器开小差啦", "Server Error"),
    /**
     * 未知错误
     */
    _999(999, "未知错误", "Server unknow");

    /**
     * 编码
     */
    private int code;
    /**
     * 中文msg
     */
    private String cnMsg;
    /**
     * 英文msg
     */
    private String enMsg;

    private QmCode(int code, String cnMsg, String enMsg) {
        this.code = code;
        this.cnMsg = cnMsg;
        this.enMsg = enMsg;
    }

    public int getCode() {
        return code;
    }

    /**
     * 根据code获取对应msg信息
     *
     * @param code
     * @return msg
     */
    public static final String getMsg(QmCode code) {
        return "cn".equalsIgnoreCase(QmFrameConstants.RESPONSE_MESSAGE_LANG) ? code.cnMsg : code.enMsg;
    }
}

```
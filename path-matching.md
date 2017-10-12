# 路径匹配

## ``ant-style`` path patterns matching

URL路径匹配算法，``nginx``的``location``匹配机制相当灵活，有兴趣可以看 [nignx location matching](http://eyesmore.iteye.com/admin/blogs/1141660)。 但``java``领域比较主流的是``ant-style``方式，它在``springframework``中使用，实现类是``org.springframework.util.AntPathMatcher``。

### 通配符

>The mapping matches URLs using the following rules:

>- ``?`` matches one character
>- ``*`` matches zero or more characters
>- ``**`` matches zero or more 'directories' in a path

>Some examples:

>- ``com/t?st.jsp`` - matches com/test.jsp but also com/tast.jsp or com/txst.jsp
>- ``com/*.jsp`` - matches all ``.jsp`` files in the com directory
>- ``com/**/test.jsp`` - matches all test.jsp files underneath the com path
>- ``org/springframework/**/*.jsp`` - matches all ``.jsp`` files underneath the ``org/springframework`` path
>- ``org/**/servlet/bla.jsp`` - matches ``org/springframework/servlet/bla.jsp`` but also ``org/springframework/testing/servlet/bla.jsp`` and ``org/servlet/bla.jsp``


### 正则&变量

上述是传统的``Ant-style``，由于现在``RESTful``特别流行，我们需要把路径中的取值放到``Controller``的变量里，比如：``/users/:id``这种形式。于是``Ant-style``也有新内容了，例如：

>- ``com/{filename:\\w+}.jsp`` will match ``com/test.jsp`` and assign the value ``test`` to the ``filename`` variable
>- ``{spring:[a-z]+}`` matches the regexp ``[a-z]+`` as a path variable named "spring"

新内容增加了两个特性：（``nginx``的``location``也支持类似语法）
- 支持正则：``com/{\\w+}.jsp`` 支持正则表达式。
- 变量赋值：还能把 ``{\\w+}`` 匹配赋值给变量 ``filename``。

>BTW, 这个比较重要的算法，多少人写的呢？
Author:
Alef Arendsen, Juergen Hoeller, Rob Harrop, Arjen Poutsma, Rossen Stoyanchev, Sam Brannen

## 样例代码

``AntPathMatcher``在``springframework``已经实现了，我们就没必要重复造轮子了。就连``shiro``也是直接 **借用** ``springframework``的源代码。

在``org.apache.shiro.util.AntPathMatcher.java`` 有专门的声明：

>This class was borrowed (with much appreciation) from the [Spring Framework](http://www.springframework.org) with modifications.  We didn't want to reinvent the wheel of great work they've done, but also didn't want to force every Shiro user to depend on Spring.
> As per the Apache 2.0 license, the original copyright notice and all author and copyright information have remained in tact.

- 一睹为快: AntPathMatcherDemo.java

``` java
import org.apache.shiro.util.AntPathMatcher;

AntPathMatcher matcher = new AntPathMatcher();

// HTTP 请求路径
String requestPath = "/user/list.jsp?location=bj";

// 配置模式：相当于 'nginx' 的 'location'
String patternPath = "/user/list.jsp**";

boolean isMatch = matcher.match(patternPath, requestPath);
System.out.println("isMatch: " + isMatch); // 输出 true
```

上述代码的语义是：当我们查询北京地区的用户列表时，请求是： "/user/list.jsp?location=bj"，它会匹配到 "/user/list.jsp**" 。因为``pattern``尾部带了 ``**``，所以能匹配``request``中的查询字符串。

但实际上严格意义上，这是不对的，因为 "/user/list.jsp?location=bj" 并不是``URL Path``，而是除掉了主机的完整路径。
以下面URL为例：``http://example.com/user/list.jsp?location=bj``为例，URL拆解：

- URL protocol: http
- URL host: example.com
- URL port: 80 (default value)
- URL Path: /user/list.jsp
- URL Query String: location=bj

所以上述代码应该改为：

``` java
import java.net.URI;
import org.apache.shiro.util.AntPathMatcher;

AntPathMatcher matcher = new AntPathMatcher();
String requestPath = new URI("http://example.com/user/list.jsp?location=bj").getPath();
System.out.println("path: " + requestPath);  // 输出 "/user/list.jsp"
String patternPath = "/user/list.jsp";
boolean isMatch = matcher.match(patternPath, requestPath); // 返回true
```

## 参考资料

- [Ant-style path patterns matching](https://stackoverflow.com/questions/2952196/learning-ant-path-style)
- [AntPathMatcher in springframework](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/util/AntPathMatcher.html)

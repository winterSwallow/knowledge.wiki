一、项目资源目录如下： 
===
```
static
    css
    plugins
    bootstrap-3.3.0
        css
        fonts
        js
templates
```
一、使用WebMvcConfigurer
===
```
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // 可配置多个匹配路径和查找路径
        registry.addResourceHandler("/static/**").addResourceLocations("classpath:/static/");
    }
}
```
二、使用配置文件
===

（1）打开或新建application.properties文件，添加如下路径配置即可。
---
```
#只可配置一个匹配路径
spring.mvc.static-path-pattern=/static/**
#可配置多个查找路径
spring.resources.static-locations=classpath:/static/
```
三、html中直接引用
===

（1）@Controller注解下无前缀@RequestMapping（"/**"） 
---
```
<!-- 访问正常 -->
<link rel="stylesheet" href="/plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="/plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="/plugins/jquery.js"></script>
<script src="/plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>

<!-- 访问正常 -->
<link rel="stylesheet" href="./plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="./plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="./plugins/jquery.js"></script>
<script src="./plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>

<!-- 访问正常 -->
<link rel="stylesheet" href="../plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="../plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="../plugins/jquery.js"></script>
<script src="../plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>
```
（2）@Controller注解下有前缀@RequestMapping（"/**"）
--- 
```
<!-- 访问正常 -->
<link rel="stylesheet" href="/plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="/plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="/plugins/jquery.js"></script>
<script src="/plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>

<!-- 访问异常 -->
<link rel="stylesheet" href="./plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="./plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="./plugins/jquery.js"></script>
<script src="./plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>

<!-- 访问正常 -->
<link rel="stylesheet" href="../plugins/bootstrap-3.3.0/css/bootstrap.min.css" type="text/css">
<link rel="stylesheet" href="../plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css" type="text/css">
<script src="../plugins/jquery.js"></script>
<script src="../plugins/bootstrap-3.3.0/js/bootstrap.min.js"></script>
```

四、html中间接引用  
（1）结果与直接引用一致
---
===

内容页：
```
<link th:replace="~{common :: bootstrap-min-css}">
<link th:replace="~{common :: bootstrap-theme-min-css}">
<script th:replace="~{common::jquery}"></script>
<script th:replace="~{common::bootstrap-min}"></script>
```

模板页：
```
<link rel="stylesheet" th:fragment="bootstrap-min-css" th:href="@{/plugins/bootstrap-3.3.0/css/bootstrap.min.css}" type="text/css">
<link rel="stylesheet" th:fragment="bootstrap-theme-min-css" th:href="@{/plugins/bootstrap-3.3.0/css/bootstrap-theme.min.css}"
          type="text/css">
<script th:fragment="jquery" th:src="@{/plugins/jquery.js}"></script>
<script th:fragment="bootstrap-min" th:src="@{/plugins/bootstrap-3.3.0/js/bootstrap.min.js}"></script>
```


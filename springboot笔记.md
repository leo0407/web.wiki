# 1. application.yml配置
## 1.1. spring.mvc.static-path-pattern的配置
>classpath:/META-INF/resources/,classpath:/resources/,classpath:/static/,classpath:/public/,file:${static-path}

classpath:/META-INF/resources/,classpath:/resources/是默认目录，不要轻易更改，否则可能导致部分页面不能访问。比如swagger-ui.html被swagger默认生成在/META-INF/resources/中

## 1.2. 字符串使用双引号强制，否则可能被识别为其他类型，尤其是数字
比如 password: 012345 会被自动当成八进制而处理为password: 5349，

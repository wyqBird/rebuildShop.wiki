# SpringBoot2 整合 JSP

## 一、页面

将原来 Spring+SpringMVC+MyBatis 工程中的 webapp 文件夹全部内容拷贝到当前 SpringBoot2 工程的 main 目录下；

删除 webapp 中的 web.xml 文件。

SpringBoot2 中的目录结构和之前工程的目录结构是一样的：

eg：

    shop-xxx-web
        src
           main
               java
               resources
               webapp
                   css
                   images
                   js
                   WEB-INF
                       jsp
                          ...
                          ...

如果这样运行后，页面显示出来，但是图片和样式都没有显示，那么可以将 webapp 下的 css、js、images 移到 resources/statics 下

eg：

    shop-xxx-web
        src
           main
               java
               resources
                   statics
                       css
                       images
                       js
               webapp
                   WEB-INF
                       jsp
                          ...
                          ...

## 二、application.yaml/application.properties(yaml 为例)

添加 mvc 的配置：

    spring:
      #jsp 支持
      mvc:
        view:
          prefix: /WEB-INF/jsp/
          suffix: .jsp

## 三、pom.xml 添加四个依赖

```Java
        <!--  servlet依赖-->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>3.1.0</version>
            <scope>provided</scope>
        </dependency>
        <!--jstl依赖-->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
        </dependency>
        <!--tomcat依赖-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>
        <!--jsp引擎-->
        <dependency>
            <groupId>org.apache.tomcat.embed</groupId>
            <artifactId>tomcat-embed-jasper</artifactId>
            <!--<scope>provided</scope>-->
        </dependency>
```

到此为止，SpringBoot2 整合 jsp 完成！
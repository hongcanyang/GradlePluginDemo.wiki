# Gradle插件 杂谈录

## gradle 基本概念

https://docs.gradle.org/current/javadoc/org/gradle/api/package-summary.html

* Project 对象

`自定义插件类是通过实现Plugin 接口，并将 org.gradle.api.Project作为模板参数，其中org.gradle.api.Project的实例对象将作为参数传给void apply(Project project)函数，根据官网，可以看出Project是与Gradle交互的主接口，通过Project可以使用gradle的所有特性，并且 Project与build.grale是一对一的关系。简而言之，就是通过代码使用Gradle，通过Project这个入口即可`
![gralde_1](media/15632445138729/gralde_1.png)

* Task
 
 `Gradle构建脚本默认的名字是build.gradle，当在shell中执行gradle命令时，Gradle会去当前目录下寻找名字是build.gradle的文件。在Gradle中一个原子性的操作叫做task，简单理解为task是Gradle脚本中的最小可执行单元。`
 
 
![gradle_2](media/15632445138729/gradle_2.png)


* Extensions

`它的作用就是通过实现自定义的 Extension，可以在 Gradle 脚本中增加类似 android 这样命名空间的配置，Gradle 可以识别这种配置，并读取里面的配置内容。`
通过Extensions来添加对应的配置

## Demo 演示

- 如何创建一个插件

- 如何配置参数

- 了解gralde 生命周期 


   https://docs.gradle.org/current/userguide/build_lifecycle.html

* 插件调试

   - 创建 Remote 调试任务
   - export GRADLE_OPTS="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=5005"
   - ./gradlew small  -Dorg.gradle.debug=true
   - debug

   - 相关问题 插件的端口目前来看只能在`5005`处理,其他端口不行。
      sudo lsof -i tcp:5005    sudo kill -9 PID



## APK打包流程

![gradle_3](media/15632445138729/gradle_3.png)

![gradle_4](media/15632445138729/gradle_4.png)




#### 问题联想？

* 大部分的开源sdk如何在项目里面实现全局的埋点处理

* 模块化中路由配置跳转@Route(uri="com.xxx.xxx")是如何实现跳转 

* APK缩身-无用的资源文件过滤如何处理

## 什么是Transform

官方API文档:
 http://google.github.io/android-gradle-dsl/javadoc/2.1/com/android/build/api/transform/Transform.html

`我们编译Android项目时，如果我们想拿到编译时产生的Class文件，并在生成Dex之前做一些处理，我们可以通过编写一个Transform来接收这些输入(编译产生的Class文件),并向已经产生的输入中添加一些东西。`

`implementation 'com.android.tools.build:gradle:2.3.3'`

![gradle_5](media/15632445138729/gradle_5.png)

```
public abstract class Transform {
    public abstract String getName();

    public abstract Set<ContentType> getInputTypes();

    public abstract Set<? super Scope> getScopes();

    public abstract boolean isIncremental(); // 是否支持增量编译
}
```

* Transform 输出目录

* Transform + Javasist 修改class文件代码

* Transform + Javasist 新增class文件

#### Transform 实现资源文件缩身方案之去掉R.class文件

* 查看R.class文件的内容，R文件有多重

* setContentView(R.layout.acitivity_main) ---> setContentView(12323213), so只要我们记录下R.class文件的静态final int 值就可以删除文件了



####  流程
 
 -  遍历收集所有的R数据  R.class or R$id.class

 - 遍历删除R文件中的数据
 
 - 过滤出R$styleable.class数据
 
 - 过滤出配置文件中配置的数据 如R$mipmap.class 文件


⚠️
 1. styleable下的数组不能删除，在class中的引用是ActionBar[index];
 2. 可以根据需要配置不删除的R文件内容
 
 
  
#### 查看流程

- 需要收集的R类信息：fullClassName = com/example/gradledemo/R$layout.class name = activity_main

https://github.com/houjinyun/Android-ThinApk


--------
查看资料汇总：
https://www.heqiangfly.com/2018/08/02/development-tool-gradle-plugin-debug/

https://juejin.im/post/5ccf02e36fb9a0322e73a3db

https://dongchuan.gitbooks.io/gradle-user-guide-/

https://android.googlesource.com/platform/tools/base/+/gradle_2.3.0

https://fucknmb.com/2017/06/01/Android-Gradle-Plugin%E6%BA%90%E7%A0%81%E9%98%85%E8%AF%BB%E4%B8%8E%E7%BC%96%E8%AF%91/

https://juejin.im/post/5cf35bde6fb9a07ed440e99a

https://www.jianshu.com/p/115bf6bc4ae5

https://docs.gradle.org/current/userguide/custom_plugins.html#custom_plugins

https://github.com/houjinyun/Android-ThinApk

https://www.jianshu.com/p/252f381a6bc4

https://www.ibm.com/developerworks/cn/java/j-lo-asm30/



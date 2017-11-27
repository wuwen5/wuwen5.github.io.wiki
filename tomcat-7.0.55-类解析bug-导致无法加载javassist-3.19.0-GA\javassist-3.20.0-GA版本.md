问题发生现象
--------------
在tomcat-7.0.55版本中使用[multi-thread-context](https://github.com/alibaba/multi-thread-context)组件启动报错
```java
15:01:44.995 ERROR localhost-startStop-1-o.a.c.s.ContextConfig: Unable to process Jar entry [com/alibaba/mtc/javassist/ByteArrayClassPath.class] from Jar [jar:file:/home/tomcat/apache-tomcat-7.0.55/lib/multithread.context-1.2.0.jar!/] for annotations
java.io.EOFException: null
    at java.io.DataInputStream.readUnsignedShort(DataInputStream.java:340) ~[na:1.7.0_71]
    at org.apache.tomcat.util.bcel.classfile.Utility.swallowMethodParameters(Utility.java:797) ~[tomcat-coyote.jar:7.0.55]
    at org.apache.tomcat.util.bcel.classfile.Attribute.readAttribute(Attribute.java:171) ~[tomcat-coyote.jar:7.0.55]
    at org.apache.tomcat.util.bcel.classfile.FieldOrMethod.<init>(FieldOrMethod.java:57) ~[tomcat-coyote.jar:7.0.55]
    at org.apache.tomcat.util.bcel.classfile.Method.<init>(Method.java:71) ~[tomcat-coyote.jar:7.0.55]
    at org.apache.tomcat.util.bcel.classfile.ClassParser.readMethods(ClassParser.java:267) ~[tomcat-coyote.jar:7.0.55]
    at org.apache.tomcat.util.bcel.classfile.ClassParser.parse(ClassParser.java:127) ~[tomcat-coyote.jar:7.0.55]
...
```

模拟问题
-----------
测试代码
```xml
    <dependency>
        <groupId>org.apache.tomcat</groupId>
        <artifactId>tomcat-coyote</artifactId>
        <version>7.0.55</version>
    </dependency>
    <dependency>
        <groupId>org.javassist</groupId>
        <artifactId>javassist</artifactId>
        <version>3.19.0-GA</version>
    </dependency>
```
```java

import org.apache.commons.io.IOUtils;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;

/**
 * Created by wuwen on 15/7/29.
 */
public class TestA {

    public static void main(String[] args) throws Exception {

        InputStream threadpool = javassist.ByteArrayClassPath.class.getResourceAsStream("ByteArrayClassPath.class");

        byte[] classByte = IOUtils.toByteArray(threadpool);

        userTomcatClassParser(classByte, "");

        //useJDKClassParser(classByte, "");

    }

    static void userTomcatClassParser(byte[] bytes, String className) throws IOException {
        org.apache.tomcat.util.bcel.classfile.ClassParser classParser = new org.apache.tomcat.util.bcel.classfile.ClassParser(new ByteArrayInputStream(bytes), className);


        org.apache.tomcat.util.bcel.classfile.JavaClass parse = classParser.parse();

        System.out.println(parse);
    }

    static void useJDKClassParser(byte[] byteCodes, String className) throws IOException {
        com.sun.org.apache.bcel.internal.classfile.ClassParser classParser2 = new com.sun.org.apache.bcel.internal.classfile.ClassParser(new ByteArrayInputStream(byteCodes), className);

        com.sun.org.apache.bcel.internal.classfile.JavaClass parse2 = classParser2.parse();

        System.out.println(parse2);
    }

}
```
```java
Exception in thread "main" java.io.EOFException
	at java.io.DataInputStream.readUnsignedShort(DataInputStream.java:340)
	at org.apache.tomcat.util.bcel.classfile.Utility.swallowMethodParameters(Utility.java:797)
	at org.apache.tomcat.util.bcel.classfile.Attribute.readAttribute(Attribute.java:171)
	at org.apache.tomcat.util.bcel.classfile.FieldOrMethod.<init>(FieldOrMethod.java:57)
	at org.apache.tomcat.util.bcel.classfile.Method.<init>(Method.java:71)
	at org.apache.tomcat.util.bcel.classfile.ClassParser.readMethods(ClassParser.java:267)
	at org.apache.tomcat.util.bcel.classfile.ClassParser.parse(ClassParser.java:127)
	at TestA.userTomcatClassParser(TestA.java:29)
	at TestA.main(TestA.java:19)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:606)
	at com.intellij.rt.execution.application.AppMain.main(AppMain.java:140)
```

## 相关连接
-  https://github.com/alibaba/multi-thread-context/issues/52
-  http://stackoverflow.com/questions/25279729/tomcat-7-annotation-scanner-and-jdk-8-with-parameters-compiler-flag-exceptions
- https://github.com/alibaba/transmittable-thread-local/pull/69
- https://github.com/mybatis/mybatis-3/issues/706

[changelog](http://tomcat.apache.org/tomcat-7.0-doc/changelog.html)
```
Tomcat 7.0.56 (violetagg)	released 2014-10-06
Catalina
fix	When scanning class files (e.g. for annotations) and reading the number of parameters in a MethodParameters structure only read a single byte (rather than two bytes) as per the JVM specification. Patch provided by Francesco Komauli. (markt)
```
tomcat-7.0.56源码修改点
  https://github.com/apache/tomcat70/commit/5107d323475eb8f34c372f1e3d07151788506df0

由javassist-3.19.0引发问题
-----------
`javassist-3.19.0-GA`版本中 https://github.com/jboss-javassist/javassist/commit/c499faf6a8579cdfd266a22c2d5ef491d3bea6cb 
增加了编译器参数`-parameters`

```xml
<compilerArgument>-parameters</compilerArgument>
```

这个是java8才有的新特性，虽然target是1.6，但是增加了编译参数，编译出来的class字节码增加了元数据,导致tomcat bug暴露出来，tomcat 7.0.56修复了对MethodParameters的支持，但tomcat7最新版本中彻底去掉了swallowMethodParameters的处理。

`javassist`相关问题[JASSIST-245](https://issues.jboss.org/browse/JASSIST-245)、
[PR#54](https://github.com/jboss-javassist/javassist/pull/54)

`javassist-3.21.0-GA`已修复。 fixed in [PR#54](https://github.com/jboss-javassist/javassist/pull/54)

其他参考
------
spring 4 构建配置
```gradle
compileJava {
    sourceCompatibility = 1.6
    targetCompatibility = 1.6
}
compileTestJava {
    sourceCompatibility = 1.8
    targetCompatibility = 1.8
    options.compilerArgs += "-parameters"
}
```
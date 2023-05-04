### boot + jar + web

#### dependencies

```console
$ cd demo_boot3.0.6_gradle_groovy_java17_jar__web
$ ./gradlew dependencies
```

```log
> Task :dependencies

------------------------------------------------------------
Root project 'demo'
------------------------------------------------------------

annotationProcessor - Annotation processors and their dependencies for source set 'main'.
No dependencies

apiElements - API elements for main. (n)
No dependencies

archives - Configuration for archive artifacts. (n)
No dependencies

bootArchives - Configuration for Spring Boot archive artifacts. (n)
No dependencies

compileClasspath - Compile classpath for source set 'main'.
\--- org.springframework.boot:spring-boot-starter-web -> 3.0.6
     +--- org.springframework.boot:spring-boot-starter:3.0.6
     |    +--- org.springframework.boot:spring-boot:3.0.6
     |    |    +--- org.springframework:spring-core:6.0.8
     |    |    |    \--- org.springframework:spring-jcl:6.0.8
     |    |    \--- org.springframework:spring-context:6.0.8
     |    |         +--- org.springframework:spring-aop:6.0.8
     |    |         |    +--- org.springframework:spring-beans:6.0.8
     |    |         |    |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         +--- org.springframework:spring-beans:6.0.8 (*)
     |    |         +--- org.springframework:spring-core:6.0.8 (*)
     |    |         \--- org.springframework:spring-expression:6.0.8
     |    |              \--- org.springframework:spring-core:6.0.8 (*)
     |    +--- org.springframework.boot:spring-boot-autoconfigure:3.0.6
     |    |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
     |    +--- org.springframework.boot:spring-boot-starter-logging:3.0.6
     |    |    +--- ch.qos.logback:logback-classic:1.4.7
     |    |    |    +--- ch.qos.logback:logback-core:1.4.7
     |    |    |    \--- org.slf4j:slf4j-api:2.0.4 -> 2.0.7
     |    |    +--- org.apache.logging.log4j:log4j-to-slf4j:2.19.0
     |    |    |    +--- org.slf4j:slf4j-api:1.7.36 -> 2.0.7
     |    |    |    \--- org.apache.logging.log4j:log4j-api:2.19.0
     |    |    \--- org.slf4j:jul-to-slf4j:2.0.7
     |    |         \--- org.slf4j:slf4j-api:2.0.7
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.springframework:spring-core:6.0.8 (*)
     |    \--- org.yaml:snakeyaml:1.33
     +--- org.springframework.boot:spring-boot-starter-json:3.0.6
     |    +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
     |    +--- org.springframework:spring-web:6.0.8
     |    |    +--- org.springframework:spring-beans:6.0.8 (*)
     |    |    +--- org.springframework:spring-core:6.0.8 (*)
     |    |    \--- io.micrometer:micrometer-observation:1.10.6
     |    |         \--- io.micrometer:micrometer-commons:1.10.6
     |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2
     |    |    |         +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2 (c)
     |    |    |         \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2 (c)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2
     |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |         \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     +--- org.springframework.boot:spring-boot-starter-tomcat:3.0.6
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     |    +--- org.apache.tomcat.embed:tomcat-embed-el:10.1.8
     |    \--- org.apache.tomcat.embed:tomcat-embed-websocket:10.1.8
     |         \--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     +--- org.springframework:spring-web:6.0.8 (*)
     \--- org.springframework:spring-webmvc:6.0.8
          +--- org.springframework:spring-aop:6.0.8 (*)
          +--- org.springframework:spring-beans:6.0.8 (*)
          +--- org.springframework:spring-context:6.0.8 (*)
          +--- org.springframework:spring-core:6.0.8 (*)
          +--- org.springframework:spring-expression:6.0.8 (*)
          \--- org.springframework:spring-web:6.0.8 (*)

compileOnly - Compile only dependencies for source set 'main'. (n)
No dependencies

default - Configuration for default artifacts. (n)
No dependencies

developmentOnly - Configuration for development-only dependencies such as Spring Boot's DevTools.
No dependencies

implementation - Implementation only dependencies for source set 'main'. (n)
\--- org.springframework.boot:spring-boot-starter-web (n)

mainSourceElements - List of source directories contained in the Main SourceSet. (n)
No dependencies

productionRuntimeClasspath
\--- org.springframework.boot:spring-boot-starter-web -> 3.0.6
     +--- org.springframework.boot:spring-boot-starter:3.0.6
     |    +--- org.springframework.boot:spring-boot:3.0.6
     |    |    +--- org.springframework:spring-core:6.0.8
     |    |    |    \--- org.springframework:spring-jcl:6.0.8
     |    |    \--- org.springframework:spring-context:6.0.8
     |    |         +--- org.springframework:spring-aop:6.0.8
     |    |         |    +--- org.springframework:spring-beans:6.0.8
     |    |         |    |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         +--- org.springframework:spring-beans:6.0.8 (*)
     |    |         +--- org.springframework:spring-core:6.0.8 (*)
     |    |         \--- org.springframework:spring-expression:6.0.8
     |    |              \--- org.springframework:spring-core:6.0.8 (*)
     |    +--- org.springframework.boot:spring-boot-autoconfigure:3.0.6
     |    |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
     |    +--- org.springframework.boot:spring-boot-starter-logging:3.0.6
     |    |    +--- ch.qos.logback:logback-classic:1.4.7
     |    |    |    +--- ch.qos.logback:logback-core:1.4.7
     |    |    |    \--- org.slf4j:slf4j-api:2.0.4 -> 2.0.7
     |    |    +--- org.apache.logging.log4j:log4j-to-slf4j:2.19.0
     |    |    |    +--- org.slf4j:slf4j-api:1.7.36 -> 2.0.7
     |    |    |    \--- org.apache.logging.log4j:log4j-api:2.19.0
     |    |    \--- org.slf4j:jul-to-slf4j:2.0.7
     |    |         \--- org.slf4j:slf4j-api:2.0.7
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.springframework:spring-core:6.0.8 (*)
     |    \--- org.yaml:snakeyaml:1.33
     +--- org.springframework.boot:spring-boot-starter-json:3.0.6
     |    +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
     |    +--- org.springframework:spring-web:6.0.8
     |    |    +--- org.springframework:spring-beans:6.0.8 (*)
     |    |    +--- org.springframework:spring-core:6.0.8 (*)
     |    |    \--- io.micrometer:micrometer-observation:1.10.6
     |    |         \--- io.micrometer:micrometer-commons:1.10.6
     |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2
     |    |    |         +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2 (c)
     |    |    |         \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2 (c)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2
     |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |         \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     +--- org.springframework.boot:spring-boot-starter-tomcat:3.0.6
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     |    +--- org.apache.tomcat.embed:tomcat-embed-el:10.1.8
     |    \--- org.apache.tomcat.embed:tomcat-embed-websocket:10.1.8
     |         \--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     +--- org.springframework:spring-web:6.0.8 (*)
     \--- org.springframework:spring-webmvc:6.0.8
          +--- org.springframework:spring-aop:6.0.8 (*)
          +--- org.springframework:spring-beans:6.0.8 (*)
          +--- org.springframework:spring-context:6.0.8 (*)
          +--- org.springframework:spring-core:6.0.8 (*)
          +--- org.springframework:spring-expression:6.0.8 (*)
          \--- org.springframework:spring-web:6.0.8 (*)

runtimeClasspath - Runtime classpath of source set 'main'.
\--- org.springframework.boot:spring-boot-starter-web -> 3.0.6
     +--- org.springframework.boot:spring-boot-starter:3.0.6
     |    +--- org.springframework.boot:spring-boot:3.0.6
     |    |    +--- org.springframework:spring-core:6.0.8
     |    |    |    \--- org.springframework:spring-jcl:6.0.8
     |    |    \--- org.springframework:spring-context:6.0.8
     |    |         +--- org.springframework:spring-aop:6.0.8
     |    |         |    +--- org.springframework:spring-beans:6.0.8
     |    |         |    |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         |    \--- org.springframework:spring-core:6.0.8 (*)
     |    |         +--- org.springframework:spring-beans:6.0.8 (*)
     |    |         +--- org.springframework:spring-core:6.0.8 (*)
     |    |         \--- org.springframework:spring-expression:6.0.8
     |    |              \--- org.springframework:spring-core:6.0.8 (*)
     |    +--- org.springframework.boot:spring-boot-autoconfigure:3.0.6
     |    |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
     |    +--- org.springframework.boot:spring-boot-starter-logging:3.0.6
     |    |    +--- ch.qos.logback:logback-classic:1.4.7
     |    |    |    +--- ch.qos.logback:logback-core:1.4.7
     |    |    |    \--- org.slf4j:slf4j-api:2.0.4 -> 2.0.7
     |    |    +--- org.apache.logging.log4j:log4j-to-slf4j:2.19.0
     |    |    |    +--- org.slf4j:slf4j-api:1.7.36 -> 2.0.7
     |    |    |    \--- org.apache.logging.log4j:log4j-api:2.19.0
     |    |    \--- org.slf4j:jul-to-slf4j:2.0.7
     |    |         \--- org.slf4j:slf4j-api:2.0.7
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.springframework:spring-core:6.0.8 (*)
     |    \--- org.yaml:snakeyaml:1.33
     +--- org.springframework.boot:spring-boot-starter-json:3.0.6
     |    +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
     |    +--- org.springframework:spring-web:6.0.8
     |    |    +--- org.springframework:spring-beans:6.0.8 (*)
     |    |    +--- org.springframework:spring-core:6.0.8 (*)
     |    |    \--- io.micrometer:micrometer-observation:1.10.6
     |    |         \--- io.micrometer:micrometer-commons:1.10.6
     |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2
     |    |    |         +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2 (c)
     |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2 (c)
     |    |    |         \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2 (c)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2
     |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2
     |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     |    \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2
     |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
     |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
     |         \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
     +--- org.springframework.boot:spring-boot-starter-tomcat:3.0.6
     |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
     |    +--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     |    +--- org.apache.tomcat.embed:tomcat-embed-el:10.1.8
     |    \--- org.apache.tomcat.embed:tomcat-embed-websocket:10.1.8
     |         \--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
     +--- org.springframework:spring-web:6.0.8 (*)
     \--- org.springframework:spring-webmvc:6.0.8
          +--- org.springframework:spring-aop:6.0.8 (*)
          +--- org.springframework:spring-beans:6.0.8 (*)
          +--- org.springframework:spring-context:6.0.8 (*)
          +--- org.springframework:spring-core:6.0.8 (*)
          +--- org.springframework:spring-expression:6.0.8 (*)
          \--- org.springframework:spring-web:6.0.8 (*)

runtimeElements - Elements of runtime for main. (n)
No dependencies

runtimeOnly - Runtime only dependencies for source set 'main'. (n)
No dependencies

testAnnotationProcessor - Annotation processors and their dependencies for source set 'test'.
No dependencies

testCompileClasspath - Compile classpath for source set 'test'.
+--- org.springframework.boot:spring-boot-starter-web -> 3.0.6
|    +--- org.springframework.boot:spring-boot-starter:3.0.6
|    |    +--- org.springframework.boot:spring-boot:3.0.6
|    |    |    +--- org.springframework:spring-core:6.0.8
|    |    |    |    \--- org.springframework:spring-jcl:6.0.8
|    |    |    \--- org.springframework:spring-context:6.0.8
|    |    |         +--- org.springframework:spring-aop:6.0.8
|    |    |         |    +--- org.springframework:spring-beans:6.0.8
|    |    |         |    |    \--- org.springframework:spring-core:6.0.8 (*)
|    |    |         |    \--- org.springframework:spring-core:6.0.8 (*)
|    |    |         +--- org.springframework:spring-beans:6.0.8 (*)
|    |    |         +--- org.springframework:spring-core:6.0.8 (*)
|    |    |         \--- org.springframework:spring-expression:6.0.8
|    |    |              \--- org.springframework:spring-core:6.0.8 (*)
|    |    +--- org.springframework.boot:spring-boot-autoconfigure:3.0.6
|    |    |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
|    |    +--- org.springframework.boot:spring-boot-starter-logging:3.0.6
|    |    |    +--- ch.qos.logback:logback-classic:1.4.7
|    |    |    |    +--- ch.qos.logback:logback-core:1.4.7
|    |    |    |    \--- org.slf4j:slf4j-api:2.0.4 -> 2.0.7
|    |    |    +--- org.apache.logging.log4j:log4j-to-slf4j:2.19.0
|    |    |    |    +--- org.slf4j:slf4j-api:1.7.36 -> 2.0.7
|    |    |    |    \--- org.apache.logging.log4j:log4j-api:2.19.0
|    |    |    \--- org.slf4j:jul-to-slf4j:2.0.7
|    |    |         \--- org.slf4j:slf4j-api:2.0.7
|    |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
|    |    +--- org.springframework:spring-core:6.0.8 (*)
|    |    \--- org.yaml:snakeyaml:1.33
|    +--- org.springframework.boot:spring-boot-starter-json:3.0.6
|    |    +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
|    |    +--- org.springframework:spring-web:6.0.8
|    |    |    +--- org.springframework:spring-beans:6.0.8 (*)
|    |    |    +--- org.springframework:spring-core:6.0.8 (*)
|    |    |    \--- io.micrometer:micrometer-observation:1.10.6
|    |    |         \--- io.micrometer:micrometer-commons:1.10.6
|    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2
|    |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2 (c)
|    |    |    |         \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2 (c)
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2
|    |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2
|    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |         \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    +--- org.springframework.boot:spring-boot-starter-tomcat:3.0.6
|    |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
|    |    +--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
|    |    +--- org.apache.tomcat.embed:tomcat-embed-el:10.1.8
|    |    \--- org.apache.tomcat.embed:tomcat-embed-websocket:10.1.8
|    |         \--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
|    +--- org.springframework:spring-web:6.0.8 (*)
|    \--- org.springframework:spring-webmvc:6.0.8
|         +--- org.springframework:spring-aop:6.0.8 (*)
|         +--- org.springframework:spring-beans:6.0.8 (*)
|         +--- org.springframework:spring-context:6.0.8 (*)
|         +--- org.springframework:spring-core:6.0.8 (*)
|         +--- org.springframework:spring-expression:6.0.8 (*)
|         \--- org.springframework:spring-web:6.0.8 (*)
\--- org.springframework.boot:spring-boot-starter-test -> 3.0.6
     +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
     +--- org.springframework.boot:spring-boot-test:3.0.6
     |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
     +--- org.springframework.boot:spring-boot-test-autoconfigure:3.0.6
     |    +--- org.springframework.boot:spring-boot:3.0.6 (*)
     |    +--- org.springframework.boot:spring-boot-test:3.0.6 (*)
     |    \--- org.springframework.boot:spring-boot-autoconfigure:3.0.6 (*)
     +--- com.jayway.jsonpath:json-path:2.7.0
     |    +--- net.minidev:json-smart:2.4.7 -> 2.4.10
     |    |    \--- net.minidev:accessors-smart:2.4.9
     |    |         \--- org.ow2.asm:asm:9.3
     |    \--- org.slf4j:slf4j-api:1.7.33 -> 2.0.7
     +--- jakarta.xml.bind:jakarta.xml.bind-api:4.0.0
     |    \--- jakarta.activation:jakarta.activation-api:2.1.0 -> 2.1.1
     +--- org.assertj:assertj-core:3.23.1
     |    \--- net.bytebuddy:byte-buddy:1.12.10 -> 1.12.23
     +--- org.hamcrest:hamcrest:2.2
     +--- org.junit.jupiter:junit-jupiter:5.9.2
     |    +--- org.junit:junit-bom:5.9.2
     |    |    +--- org.junit.jupiter:junit-jupiter:5.9.2 (c)
     |    |    +--- org.junit.jupiter:junit-jupiter-api:5.9.2 (c)
     |    |    +--- org.junit.jupiter:junit-jupiter-params:5.9.2 (c)
     |    |    \--- org.junit.platform:junit-platform-commons:1.9.2 (c)
     |    +--- org.junit.jupiter:junit-jupiter-api:5.9.2
     |    |    +--- org.junit:junit-bom:5.9.2 (*)
     |    |    +--- org.opentest4j:opentest4j:1.2.0
     |    |    +--- org.junit.platform:junit-platform-commons:1.9.2
     |    |    |    +--- org.junit:junit-bom:5.9.2 (*)
     |    |    |    \--- org.apiguardian:apiguardian-api:1.1.2
     |    |    \--- org.apiguardian:apiguardian-api:1.1.2
     |    \--- org.junit.jupiter:junit-jupiter-params:5.9.2
     |         +--- org.junit:junit-bom:5.9.2 (*)
     |         +--- org.junit.jupiter:junit-jupiter-api:5.9.2 (*)
     |         \--- org.apiguardian:apiguardian-api:1.1.2
     +--- org.mockito:mockito-core:4.8.1
     |    +--- net.bytebuddy:byte-buddy:1.12.16 -> 1.12.23
     |    \--- net.bytebuddy:byte-buddy-agent:1.12.16 -> 1.12.23
     +--- org.mockito:mockito-junit-jupiter:4.8.1
     |    \--- org.mockito:mockito-core:4.8.1 (*)
     +--- org.skyscreamer:jsonassert:1.5.1
     |    \--- com.vaadin.external.google:android-json:0.0.20131108.vaadin1
     +--- org.springframework:spring-core:6.0.8 (*)
     +--- org.springframework:spring-test:6.0.8
     |    \--- org.springframework:spring-core:6.0.8 (*)
     \--- org.xmlunit:xmlunit-core:2.9.1

testCompileOnly - Compile only dependencies for source set 'test'. (n)
No dependencies

testImplementation - Implementation only dependencies for source set 'test'. (n)
\--- org.springframework.boot:spring-boot-starter-test (n)

testResultsElementsForTest - Directory containing binary results of running tests for the test Test Suite's test target. (n)
No dependencies

testRuntimeClasspath - Runtime classpath of source set 'test'.
+--- org.springframework.boot:spring-boot-starter-web -> 3.0.6
|    +--- org.springframework.boot:spring-boot-starter:3.0.6
|    |    +--- org.springframework.boot:spring-boot:3.0.6
|    |    |    +--- org.springframework:spring-core:6.0.8
|    |    |    |    \--- org.springframework:spring-jcl:6.0.8
|    |    |    \--- org.springframework:spring-context:6.0.8
|    |    |         +--- org.springframework:spring-aop:6.0.8
|    |    |         |    +--- org.springframework:spring-beans:6.0.8
|    |    |         |    |    \--- org.springframework:spring-core:6.0.8 (*)
|    |    |         |    \--- org.springframework:spring-core:6.0.8 (*)
|    |    |         +--- org.springframework:spring-beans:6.0.8 (*)
|    |    |         +--- org.springframework:spring-core:6.0.8 (*)
|    |    |         \--- org.springframework:spring-expression:6.0.8
|    |    |              \--- org.springframework:spring-core:6.0.8 (*)
|    |    +--- org.springframework.boot:spring-boot-autoconfigure:3.0.6
|    |    |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
|    |    +--- org.springframework.boot:spring-boot-starter-logging:3.0.6
|    |    |    +--- ch.qos.logback:logback-classic:1.4.7
|    |    |    |    +--- ch.qos.logback:logback-core:1.4.7
|    |    |    |    \--- org.slf4j:slf4j-api:2.0.4 -> 2.0.7
|    |    |    +--- org.apache.logging.log4j:log4j-to-slf4j:2.19.0
|    |    |    |    +--- org.slf4j:slf4j-api:1.7.36 -> 2.0.7
|    |    |    |    \--- org.apache.logging.log4j:log4j-api:2.19.0
|    |    |    \--- org.slf4j:jul-to-slf4j:2.0.7
|    |    |         \--- org.slf4j:slf4j-api:2.0.7
|    |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
|    |    +--- org.springframework:spring-core:6.0.8 (*)
|    |    \--- org.yaml:snakeyaml:1.33
|    +--- org.springframework.boot:spring-boot-starter-json:3.0.6
|    |    +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
|    |    +--- org.springframework:spring-web:6.0.8
|    |    |    +--- org.springframework:spring-beans:6.0.8 (*)
|    |    |    +--- org.springframework:spring-core:6.0.8 (*)
|    |    |    \--- io.micrometer:micrometer-observation:1.10.6
|    |    |         \--- io.micrometer:micrometer-commons:1.10.6
|    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2
|    |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2 (c)
|    |    |    |         +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2 (c)
|    |    |    |         \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2 (c)
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2
|    |    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jdk8:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    +--- com.fasterxml.jackson.datatype:jackson-datatype-jsr310:2.14.2
|    |    |    +--- com.fasterxml.jackson.core:jackson-annotations:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |    |    +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |    |    \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    |    \--- com.fasterxml.jackson.module:jackson-module-parameter-names:2.14.2
|    |         +--- com.fasterxml.jackson.core:jackson-core:2.14.2 (*)
|    |         +--- com.fasterxml.jackson.core:jackson-databind:2.14.2 (*)
|    |         \--- com.fasterxml.jackson:jackson-bom:2.14.2 (*)
|    +--- org.springframework.boot:spring-boot-starter-tomcat:3.0.6
|    |    +--- jakarta.annotation:jakarta.annotation-api:2.1.1
|    |    +--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
|    |    +--- org.apache.tomcat.embed:tomcat-embed-el:10.1.8
|    |    \--- org.apache.tomcat.embed:tomcat-embed-websocket:10.1.8
|    |         \--- org.apache.tomcat.embed:tomcat-embed-core:10.1.8
|    +--- org.springframework:spring-web:6.0.8 (*)
|    \--- org.springframework:spring-webmvc:6.0.8
|         +--- org.springframework:spring-aop:6.0.8 (*)
|         +--- org.springframework:spring-beans:6.0.8 (*)
|         +--- org.springframework:spring-context:6.0.8 (*)
|         +--- org.springframework:spring-core:6.0.8 (*)
|         +--- org.springframework:spring-expression:6.0.8 (*)
|         \--- org.springframework:spring-web:6.0.8 (*)
\--- org.springframework.boot:spring-boot-starter-test -> 3.0.6
     +--- org.springframework.boot:spring-boot-starter:3.0.6 (*)
     +--- org.springframework.boot:spring-boot-test:3.0.6
     |    \--- org.springframework.boot:spring-boot:3.0.6 (*)
     +--- org.springframework.boot:spring-boot-test-autoconfigure:3.0.6
     |    +--- org.springframework.boot:spring-boot:3.0.6 (*)
     |    +--- org.springframework.boot:spring-boot-test:3.0.6 (*)
     |    \--- org.springframework.boot:spring-boot-autoconfigure:3.0.6 (*)
     +--- com.jayway.jsonpath:json-path:2.7.0
     |    +--- net.minidev:json-smart:2.4.7 -> 2.4.10
     |    |    \--- net.minidev:accessors-smart:2.4.9
     |    |         \--- org.ow2.asm:asm:9.3
     |    \--- org.slf4j:slf4j-api:1.7.33 -> 2.0.7
     +--- jakarta.xml.bind:jakarta.xml.bind-api:4.0.0
     |    \--- jakarta.activation:jakarta.activation-api:2.1.0 -> 2.1.1
     +--- org.assertj:assertj-core:3.23.1
     |    \--- net.bytebuddy:byte-buddy:1.12.10 -> 1.12.23
     +--- org.hamcrest:hamcrest:2.2
     +--- org.junit.jupiter:junit-jupiter:5.9.2
     |    +--- org.junit:junit-bom:5.9.2
     |    |    +--- org.junit.jupiter:junit-jupiter:5.9.2 (c)
     |    |    +--- org.junit.jupiter:junit-jupiter-api:5.9.2 (c)
     |    |    +--- org.junit.jupiter:junit-jupiter-engine:5.9.2 (c)
     |    |    +--- org.junit.jupiter:junit-jupiter-params:5.9.2 (c)
     |    |    +--- org.junit.platform:junit-platform-commons:1.9.2 (c)
     |    |    \--- org.junit.platform:junit-platform-engine:1.9.2 (c)
     |    +--- org.junit.jupiter:junit-jupiter-api:5.9.2
     |    |    +--- org.junit:junit-bom:5.9.2 (*)
     |    |    +--- org.opentest4j:opentest4j:1.2.0
     |    |    \--- org.junit.platform:junit-platform-commons:1.9.2
     |    |         \--- org.junit:junit-bom:5.9.2 (*)
     |    +--- org.junit.jupiter:junit-jupiter-params:5.9.2
     |    |    +--- org.junit:junit-bom:5.9.2 (*)
     |    |    \--- org.junit.jupiter:junit-jupiter-api:5.9.2 (*)
     |    \--- org.junit.jupiter:junit-jupiter-engine:5.9.2
     |         +--- org.junit:junit-bom:5.9.2 (*)
     |         +--- org.junit.platform:junit-platform-engine:1.9.2
     |         |    +--- org.junit:junit-bom:5.9.2 (*)
     |         |    +--- org.opentest4j:opentest4j:1.2.0
     |         |    \--- org.junit.platform:junit-platform-commons:1.9.2 (*)
     |         \--- org.junit.jupiter:junit-jupiter-api:5.9.2 (*)
     +--- org.mockito:mockito-core:4.8.1
     |    +--- net.bytebuddy:byte-buddy:1.12.16 -> 1.12.23
     |    +--- net.bytebuddy:byte-buddy-agent:1.12.16 -> 1.12.23
     |    \--- org.objenesis:objenesis:3.2
     +--- org.mockito:mockito-junit-jupiter:4.8.1
     |    +--- org.mockito:mockito-core:4.8.1 (*)
     |    \--- org.junit.jupiter:junit-jupiter-api:5.9.1 -> 5.9.2 (*)
     +--- org.skyscreamer:jsonassert:1.5.1
     |    \--- com.vaadin.external.google:android-json:0.0.20131108.vaadin1
     +--- org.springframework:spring-core:6.0.8 (*)
     +--- org.springframework:spring-test:6.0.8
     |    \--- org.springframework:spring-core:6.0.8 (*)
     \--- org.xmlunit:xmlunit-core:2.9.1

testRuntimeOnly - Runtime only dependencies for source set 'test'. (n)
No dependencies

(c) - dependency constraint
(*) - dependencies omitted (listed previously)

(n) - Not resolved (configuration is not meant to be resolved)

A web-based, searchable dependency report is available by adding the --scan option.

BUILD SUCCESSFUL in 2s
1 actionable task: 1 executed
```


### bootstraping

```console
$ cd demo_boot3.0.6_gradle_groovy_java17_jar__web
$ LOGGING_LEVEL_ROOT=TRACE ./gradlew bootRun
```

```log
> Task :bootRun
2023-05-04T10:49:24.916+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.ApplicationContextFactory] names: [org.springframework.boot.web.reactive.context.ReactiveWebServerApplicationContextFactory, org.springframework.boot.web.servlet.context.ServletWebServerApplicationContextFactory]

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v3.0.6)

2023-05-04T10:49:24.920+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.ApplicationContextFactory] names: [org.springframework.boot.web.reactive.context.ReactiveWebServerApplicationContextFactory, org.springframework.boot.web.servlet.context.ServletWebServerApplicationContextFactory]
2023-05-04T10:49:24.949+09:00 TRACE 8776 --- [           main] o.s.c.a.ClassPathBeanDefinitionScanner   : JSR-250 'jakarta.annotation.ManagedBean' found and supported for component scanning
2023-05-04T10:49:24.957+09:00  INFO 8776 --- [           main] com.example.demo.DemoApplication         : Starting DemoApplication using Java 17.0.7 with PID 8776 (/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main started by iolo in /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web)
2023-05-04T10:49:24.957+09:00 DEBUG 8776 --- [           main] com.example.demo.DemoApplication         : Running with Spring Boot v3.0.6, Spring v6.0.8
2023-05-04T10:49:24.958+09:00  INFO 8776 --- [           main] com.example.demo.DemoApplication         : No active profile set, falling back to 1 default profile: "default"
2023-05-04T10:49:24.959+09:00 DEBUG 8776 --- [           main] o.s.boot.SpringApplication               : Loading source class com.example.demo.DemoApplication
2023-05-04T10:49:24.964+09:00 TRACE 8776 --- [           main] o.s.c.a.ClassPathBeanDefinitionScanner   : JSR-250 'jakarta.annotation.ManagedBean' found and supported for component scanning
2023-05-04T10:49:24.994+09:00 TRACE 8776 --- [           main] uePropertySourceEnvironmentPostProcessor : RandomValuePropertySource add to Environment
2023-05-04T10:49:24.994+09:00 TRACE 8776 --- [           main] b.c.c.ConfigDataEnvironmentPostProcessor : Post-processing environment to add config data
2023-05-04T10:49:24.994+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Building config data environment contributors
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'configurationProperties'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'servletConfigInitParams'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'servletContextInitParams'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'systemProperties'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'systemEnvironment'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating wrapped config data contributor for 'random'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Adding initial config data import from location 'optional:file:./;optional:file:./config/;optional:file:./config/*/'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Adding initial config data import from location 'optional:classpath:/;optional:classpath:/config/'
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Processing initial config data environment contributors without activation context
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports for phase BEFORE_PROFILE_ACTIVATION. no activation context
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports [optional:file:./;optional:file:./config/;optional:file:./config/*/]
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.yaml
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.yml
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.xml
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.properties
2023-05-04T10:49:24.995+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.yaml
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.yml
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.xml
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.properties
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Considering resource file [.] from location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataLoaders   : Loading file [.] using loader org.springframework.boot.context.config.StandardConfigDataLoader
2023-05-04T10:49:24.996+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Loaded resource file [.] from location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:24.999+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Imported 1 resource [file [.]]
2023-05-04T10:49:24.999+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports [optional:classpath:/;optional:classpath:/config/]
2023-05-04T10:49:24.999+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.yaml
2023-05-04T10:49:24.999+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.yml
2023-05-04T10:49:24.999+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.xml
2023-05-04T10:49:25.003+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.yaml
2023-05-04T10:49:25.003+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.yml
2023-05-04T10:49:25.003+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.xml
2023-05-04T10:49:25.003+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.properties
2023-05-04T10:49:25.003+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Considering resource class path resource [application.properties] from location optional:classpath:/;optional:classpath:/config/
2023-05-04T10:49:25.004+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataLoaders   : Loading class path resource [application.properties] using loader org.springframework.boot.context.config.StandardConfigDataLoader
2023-05-04T10:49:25.004+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Loaded resource class path resource [application.properties] from location optional:classpath:/;optional:classpath:/config/
2023-05-04T10:49:25.004+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Imported 1 resource [class path resource [application.properties]]
2023-05-04T10:49:25.005+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processed imports for of 2 contributors
2023-05-04T10:49:25.005+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Creating config data activation context from initial contributions
2023-05-04T10:49:25.005+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Processing config data environment contributors with initial activation context
2023-05-04T10:49:25.006+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports for phase BEFORE_PROFILE_ACTIVATION. [ConfigDataActivationContext@42e25b0b cloudPlatform = [null], profiles = [null]]
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processed imports for of 0 contributors
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Deducing profiles from current config data environment contributors
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Processing config data environment contributors with profile activation context
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports for phase AFTER_PROFILE_ACTIVATION. [ConfigDataActivationContext@39b43d60 cloudPlatform = [null], profiles = [Profiles@44be0077 active = '[]', default = '[default]', accepted = '[default]']]
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports [optional:file:./;optional:file:./config/;optional:file:./config/*/]
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.yaml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.yml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.xml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application.properties
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.yaml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.yml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.xml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application.properties
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application-default.yaml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application-default.yml
2023-05-04T10:49:25.007+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application-default.xml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./application-default.properties
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application-default.yaml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application-default.yml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application-default.xml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource file:./config/application-default.properties
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Considering resource file [.] from location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Already loaded resource file [.] ignoring location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Considering resource file [.] from location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Already loaded resource file [.] ignoring location optional:file:./;optional:file:./config/;optional:file:./config/*/
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Nothing imported
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processing imports [optional:classpath:/;optional:classpath:/config/]
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.yaml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.yml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application.xml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.yaml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.yml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.xml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application.properties
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application-default.yaml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application-default.yml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application-default.xml
2023-05-04T10:49:25.008+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/application-default.properties
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application-default.yaml
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application-default.yml
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application-default.xml
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] b.c.c.StandardConfigDataLocationResolver : Skipping missing resource classpath:/config/application-default.properties
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Considering resource class path resource [application.properties] from location optional:classpath:/;optional:classpath:/config/
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] o.s.b.context.config.ConfigDataImporter  : Already loaded resource class path resource [application.properties] ignoring location optional:classpath:/;optional:classpath:/config/
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Nothing imported
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] .b.c.c.ConfigDataEnvironmentContributors : Processed imports for of 2 contributors
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Applying config data environment contributions
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Setting default profiles: [default]
2023-05-04T10:49:25.009+09:00 TRACE 8776 --- [           main] o.s.b.c.config.ConfigDataEnvironment     : Setting active profiles: []
2023-05-04T10:49:25.015+09:00 TRACE 8776 --- [           main] ConfigServletWebServerApplicationContext : Refreshing org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39, started on Thu May 04 10:49:25 KST 2023
2023-05-04T10:49:25.021+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Registering scope 'request' with implementation [org.springframework.web.context.request.RequestScope@3fc79729]
2023-05-04T10:49:25.021+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Registering scope 'session' with implementation [org.springframework.web.context.request.SessionScope@127a7a2e]
2023-05-04T10:49:25.030+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.context.annotation.internalConfigurationAnnotationProcessor'
2023-05-04T10:49:25.030+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.context.annotation.internalConfigurationAnnotationProcessor'
2023-05-04T10:49:25.038+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.038+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.039+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.040+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.beans.BeanInfoFactory] names: []
2023-05-04T10:49:25.041+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Getting BeanInfo for class [org.springframework.context.annotation.ConfigurationClassPostProcessor]
2023-05-04T10:49:25.043+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Caching PropertyDescriptors for class [org.springframework.context.annotation.ConfigurationClassPostProcessor]
2023-05-04T10:49:25.043+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'applicationStartup' of type [org.springframework.core.metrics.ApplicationStartup]
2023-05-04T10:49:25.044+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'beanClassLoader' of type [java.lang.ClassLoader]
2023-05-04T10:49:25.044+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'beanExcludedFromAotProcessing' of type [boolean]
2023-05-04T10:49:25.044+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'beanNameGenerator' of type [org.springframework.beans.factory.support.BeanNameGenerator]
2023-05-04T10:49:25.045+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'class' of type [java.lang.Class]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'environment' of type [org.springframework.core.env.Environment]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'metadataReaderFactory' of type [org.springframework.core.type.classreading.MetadataReaderFactory]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'order' of type [int]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'problemReporter' of type [org.springframework.beans.factory.parsing.ProblemReporter]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'resourceLoader' of type [org.springframework.core.io.ResourceLoader]
2023-05-04T10:49:25.047+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'sourceExtractor' of type [org.springframework.beans.factory.parsing.SourceExtractor]
2023-05-04T10:49:25.050+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.context.annotation.internalConfigurationAnnotationProcessor'
2023-05-04T10:49:25.057+09:00 TRACE 8776 --- [           main] o.s.c.a.ClassPathBeanDefinitionScanner   : JSR-250 'jakarta.annotation.ManagedBean' found and supported for component scanning
2023-05-04T10:49:25.059+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved module-path location pattern [com/example/demo/**/*.class] to resources []
2023-05-04T10:49:25.060+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved module-path location pattern [com/example/demo/] to resources []
2023-05-04T10:49:25.060+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved classpath location [com/example/demo/] to resources [file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo]]
2023-05-04T10:49:25.061+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Searching directory [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo] for files matching pattern [**/*.class]
2023-05-04T10:49:25.065+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved location pattern [classpath*:com/example/demo/**/*.class] to resources [file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]]
2023-05-04T10:49:25.065+09:00 TRACE 8776 --- [           main] o.s.c.a.ClassPathBeanDefinitionScanner   : Scanning file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]
2023-05-04T10:49:25.075+09:00 TRACE 8776 --- [           main] o.s.c.a.ClassPathBeanDefinitionScanner   : Ignored because not matching any filter: file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]
2023-05-04T10:49:25.082+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.AutoConfigurationImportFilter] names: [org.springframework.boot.autoconfigure.condition.OnBeanCondition, org.springframework.boot.autoconfigure.condition.OnClassCondition, org.springframework.boot.autoconfigure.condition.OnWebApplicationCondition]
2023-05-04T10:49:25.090+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.amqp.RabbitAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.rabbitmq.client.Channel'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.batch.BatchAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.batch.core.launch.JobLauncher'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cassandra.CassandraAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.couchbase.CouchbaseAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.dao.PersistenceExceptionTranslationAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.cassandra.CassandraDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.cassandra.CassandraReactiveDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession'
2023-05-04T10:49:25.103+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.cassandra.CassandraReactiveRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.cassandra.ReactiveSession'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.cassandra.CassandraRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.couchbase.CouchbaseDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Bucket'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.couchbase.CouchbaseReactiveDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.couchbase.CouchbaseReactiveRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.couchbase.CouchbaseRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Bucket'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.elasticsearch.ElasticsearchDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.client.elc.ElasticsearchTemplate'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.elasticsearch.ElasticsearchRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.repository.ElasticsearchRepository'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.elasticsearch.ReactiveElasticsearchRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.client.elc.ReactiveElasticsearchClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.jdbc.JdbcRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.jdbc.repository.config.AbstractJdbcConfiguration'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.jpa.JpaRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.jpa.repository.JpaRepository'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.ldap.LdapRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.ldap.repository.LdapRepository'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.mongo.MongoDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.mongo.MongoReactiveDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.mongo.MongoReactiveRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.mongo.MongoRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.neo4j.Neo4jDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.neo4j.Neo4jReactiveDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.neo4j.Neo4jReactiveRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.neo4j.Neo4jRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.r2dbc.R2dbcDataAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.r2dbc.core.R2dbcEntityTemplate'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.r2dbc.R2dbcRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.r2dbc.spi.ConnectionFactory'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.redis.core.RedisOperations'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.redis.RedisReactiveAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.redis.RedisRepositoriesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.redis.repository.configuration.EnableRedisRepositories'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.rest.RepositoryRestMvcAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.rest.webmvc.config.RepositoryRestMvcConfiguration'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.data.web.SpringDataWebAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.web.PageableHandlerMethodArgumentResolver'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.elasticsearch.ElasticsearchClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'co.elastic.clients.elasticsearch.ElasticsearchClient'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.elasticsearch.ElasticsearchRestClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.elasticsearch.client.RestClientBuilder'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.elasticsearch.ReactiveElasticsearchClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'co.elastic.clients.transport.ElasticsearchTransport'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.flyway.FlywayAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.flywaydb.core.Flyway'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.freemarker.FreeMarkerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'freemarker.template.Configuration'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.GraphQlAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.data.GraphQlReactiveQueryByExampleAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.data.GraphQlReactiveQuerydslAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.data.GraphQlQueryByExampleAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.data.GraphQlQuerydslAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.reactive.GraphQlWebFluxAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.104+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.rsocket.GraphQlRSocketAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.rsocket.RSocketGraphQlClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.security.GraphQlWebFluxSecurityAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.security.GraphQlWebMvcSecurityAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.graphql.servlet.GraphQlWebMvcAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'graphql.GraphQL'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'groovy.text.markup.MarkupTemplateEngine'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.gson.GsonAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.google.gson.Gson'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.h2.H2ConsoleAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.h2.server.web.JakartaWebServlet'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.hateoas.HypermediaAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.hateoas.EntityModel'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.hazelcast.HazelcastAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.hazelcast.HazelcastJpaDependencyAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.codec.CodecsAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.influx.InfluxDbAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.influxdb.InfluxDB'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.integration.IntegrationAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.integration.config.EnableIntegration'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jdbc.JdbcTemplateAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jdbc.core.JdbcTemplate'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jdbc.JndiDataSourceAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jdbc.XADataSourceAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.transaction.TransactionManager'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jdbc.DataSourceTransactionManagerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jdbc.core.JdbcTemplate'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jersey.JerseyAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.glassfish.jersey.server.spring.SpringComponentProvider'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jms.JmsAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.jms.Message'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jms.JndiConnectionFactoryAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jms.core.JmsTemplate'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jms.artemis.ArtemisAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.jms.ConnectionFactory'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jooq.JooqAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.jooq.DSLContext'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jsonb.JsonbAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.json.bind.Jsonb'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.kafka.KafkaAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.kafka.core.KafkaTemplate'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.ldap.embedded.EmbeddedLdapAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.unboundid.ldap.listener.InMemoryDirectoryServer'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.ldap.LdapAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.ldap.core.ContextSource'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.liquibase.LiquibaseAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'liquibase.change.DatabaseChange'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.mail.MailSenderAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.activation.MimeType'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.mongo.MongoReactiveAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.mustache.MustacheAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.samskivert.mustache.Mustache'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.neo4j.Neo4jAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.netty.NettyAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.netty.util.NettyRuntime'
2023-05-04T10:49:25.105+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.persistence.EntityManager'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.quartz.QuartzAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.quartz.Scheduler'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.r2dbc.R2dbcAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.r2dbc.spi.ConnectionFactory'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.r2dbc.R2dbcTransactionManagerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.r2dbc.connection.R2dbcTransactionManager'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.rsocket.RSocketMessagingAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.rsocket.RSocket'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.rsocket.RSocketRequesterAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.rsocket.RSocket'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.rsocket.RSocketServerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.rsocket.core.RSocketServer'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.rsocket.RSocketStrategiesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'io.netty.buffer.PooledByteBufAllocator'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.servlet.SecurityAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.authentication.DefaultAuthenticationEventPublisher'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.servlet.UserDetailsServiceAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.authentication.AuthenticationManager'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.servlet.SecurityFilterAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.config.http.SessionCreationPolicy'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.reactive.ReactiveSecurityAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.reactive.ReactiveUserDetailsServiceAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.authentication.ReactiveAuthenticationManager'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.rsocket.RSocketSecurityAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.rsocket.core.SecuritySocketAcceptorInterceptor'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.saml2.Saml2RelyingPartyAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.saml2.provider.service.registration.RelyingPartyRegistrationRepository'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.sendgrid.SendGridAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'com.sendgrid.SendGrid'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.session.SessionAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.session.Session'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.oauth2.client.servlet.OAuth2ClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.config.annotation.web.configuration.EnableWebSecurity'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.oauth2.client.reactive.ReactiveOAuth2ClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.oauth2.resource.servlet.OAuth2ResourceServerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.oauth2.server.resource.authentication.BearerTokenAuthenticationToken'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.security.oauth2.resource.reactive.ReactiveOAuth2ResourceServerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.security.config.annotation.web.reactive.EnableWebFluxSecurity'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.thymeleaf.ThymeleafAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.thymeleaf.spring6.SpringTemplateEngine'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.transaction.TransactionAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.transaction.PlatformTransactionManager'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.transaction.jta.JtaAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.transaction.Transaction'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.validation.ValidationAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.validation.executable.ExecutableValidator'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.HttpHandlerAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.DispatcherHandler'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.ReactiveMultipartAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.WebFluxAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.WebSessionIdResolverAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'reactor.core.publisher.Mono'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.error.ErrorWebFluxAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.function.client.ClientHttpConnectorAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.reactive.function.client.WebClientAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketMessagingAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.webservices.WebServicesAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.ws.transport.http.MessageDispatcherServlet'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.webservices.client.WebServiceTemplateAutoConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.oxm.Marshaller'
2023-05-04T10:49:25.106+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.107+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.reactive.ReactiveWebServerFactoryAutoConfiguration did not match due to @ConditionalOnWebApplication did not find reactive web application classes
2023-05-04T10:49:25.107+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.websocket.reactive.WebSocketReactiveAutoConfiguration did not match due to @ConditionalOnWebApplication did not find reactive web application classes
2023-05-04T10:49:25.107+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.108+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.mail.MailSenderValidatorAutoConfiguration did not match due to @ConditionalOnSingleCandidate did not find required type 'org.springframework.mail.javamail.JavaMailSenderImpl'
2023-05-04T10:49:25.111+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 118 auto configuration class in 18 ms
2023-05-04T10:49:25.111+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.AutoConfigurationImportListener] names: [org.springframework.boot.autoconfigure.condition.ConditionEvaluationReportAutoConfigurationImportListener]
2023-05-04T10:49:25.111+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.115+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.119+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.127+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved module-path location pattern [messages.properties] to resources []
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved classpath location [messages.properties] to resources []
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] utoConfiguration$ResourceBundleCondition : Condition MessageSourceAutoConfiguration.ResourceBundleCondition on org.springframework.boot.autoconfigure.context.MessageSourceAutoConfiguration did not match due to ResourceBundle did not find bundle with basename messages
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.128+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.131+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'jakarta.websocket.server.ServerContainer'
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.132+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.133+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.134+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$UndertowWebSocketConfiguration did not match due to @ConditionalOnClass did not find required class 'io.undertow.websockets.jsr.Bootstrap'
2023-05-04T10:49:25.134+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.134+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$JettyWebSocketConfiguration did not match due to @ConditionalOnClass did not find required class 'org.eclipse.jetty.websocket.jakarta.server.config.JakartaWebSocketServletContainerInitializer'
2023-05-04T10:49:25.134+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.135+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration matched due to @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.tomcat.websocket.server.WsSci'
2023-05-04T10:49:25.135+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.135+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.135+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.135+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.136+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRequest'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.137+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.141+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration$ForwardedHeaderFilterConfiguration did not match due to @ConditionalOnProperty (server.forward-headers-strategy=framework) did not find property 'server.forward-headers-strategy'
2023-05-04T10:49:25.141+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.144+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol'
2023-05-04T10:49:25.144+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.144+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.144+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.144+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedJetty did not match due to @ConditionalOnClass did not find required classes 'org.eclipse.jetty.server.Server', 'org.eclipse.jetty.util.Loader', 'org.eclipse.jetty.webapp.WebAppContext'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedUndertow did not match due to @ConditionalOnClass did not find required classes 'io.undertow.Undertow', 'org.xnio.SslClientAuthMode'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.145+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet'
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.146+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] n$DispatcherServletRegistrationCondition : Condition DispatcherServletAutoConfiguration.DispatcherServletRegistrationCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration matched due to DispatcherServlet Registration did not find servlet registration bean
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.148+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] ration$DefaultDispatcherServletCondition : Condition DispatcherServletAutoConfiguration.DefaultDispatcherServletCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to Default DispatcherServlet did not find dispatcher servlet beans
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.149+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] ration$DefaultDispatcherServletCondition : Condition DispatcherServletAutoConfiguration.DefaultDispatcherServletCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to Default DispatcherServlet did not find dispatcher servlet beans
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.150+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.151+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.152+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.155+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration matched due to @ConditionalOnProperty (server.error.whitelabel.enabled) matched
2023-05-04T10:49:25.155+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.155+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.template.TemplateAvailabilityProvider] names: [org.springframework.boot.autoconfigure.freemarker.FreeMarkerTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.mustache.MustacheTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.thymeleaf.ThymeleafTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.web.servlet.JspTemplateAvailabilityProvider]
2023-05-04T10:49:25.157+09:00 TRACE 8776 --- [           main] figuration$ErrorTemplateMissingCondition : Condition ErrorMvcAutoConfiguration.ErrorTemplateMissingCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration matched due to ErrorTemplate Missing did not find error template view
2023-05-04T10:49:25.157+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.158+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.159+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.159+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.159+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.159+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.159+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.160+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.163+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.163+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.163+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.166+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.166+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.166+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.167+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$ProblemDetailsErrorHandlingConfiguration did not match due to @ConditionalOnProperty (spring.mvc.problemdetails.enabled=true) did not find property 'enabled'
2023-05-04T10:49:25.167+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.168+09:00 TRACE 8776 --- [           main] .s.b.a.w.OnEnabledResourceChainCondition : Condition OnEnabledResourceChainCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$ResourceChainCustomizerConfiguration did not match due to @ConditionalOnEnabledResourceChain did not find class org.webjars.WebJarAssetLocator
2023-05-04T10:49:25.168+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.169+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.jmx.export.MBeanExporter'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.jmx.JmxAutoConfiguration did not match due to @ConditionalOnProperty (spring.jmx.enabled=true) did not find property 'enabled'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.admin.SpringApplicationAdminJmxAutoConfiguration did not match due to @ConditionalOnProperty (spring.application.admin.enabled=true) did not find property 'enabled'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.170+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.171+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration matched due to @ConditionalOnProperty (spring.aop.auto=true) matched
2023-05-04T10:49:25.171+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.171+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.171+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.171+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration matched due to @ConditionalOnMissingClass did not find unwanted class 'org.aspectj.weaver.Advice'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration matched due to @ConditionalOnProperty (spring.aop.proxy-target-class=true) matched
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.172+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$AspectJAutoProxyingConfiguration did not match due to @ConditionalOnClass did not find required class 'org.aspectj.weaver.Advice'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.173+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.174+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.177+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.module.paramnames.ParameterNamesModule'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.178+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.cache.CacheManager'
2023-05-04T10:49:25.179+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.180+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.180+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.180+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.183+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.183+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.183+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.JCacheCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'javax.cache.Caching'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.HazelcastCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance'
2023-05-04T10:49:25.184+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.CouchbaseCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.InfinispanCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'org.infinispan.spring.embedded.provider.SpringEmbeddedCacheManager'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.RedisCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.data.redis.connection.RedisConnectionFactory'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.Cache2kCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'org.cache2k.Cache2kBuilder'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.CaffeineCacheConfiguration did not match due to @ConditionalOnClass did not find required class 'com.github.benmanes.caffeine.cache.Caffeine'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.a.AutoConfigurationImportSelector  : Filtered 1 auto configuration class in 0 ms
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.185+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.186+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.186+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.186+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.a.cache.CacheCondition             : Condition CacheCondition on org.springframework.boot.autoconfigure.cache.GenericCacheConfiguration matched due to Cache org.springframework.boot.autoconfigure.cache.GenericCacheConfiguration automatic cache type
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.a.cache.CacheCondition             : Condition CacheCondition on org.springframework.boot.autoconfigure.cache.SimpleCacheConfiguration matched due to Cache org.springframework.boot.autoconfigure.cache.SimpleCacheConfiguration automatic cache type
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.187+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.188+09:00 TRACE 8776 --- [           main] o.s.b.a.cache.CacheCondition             : Condition CacheCondition on org.springframework.boot.autoconfigure.cache.NoOpCacheConfiguration matched due to Cache org.springframework.boot.autoconfigure.cache.NoOpCacheConfiguration automatic cache type
2023-05-04T10:49:25.188+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.188+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.188+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.188+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration$CacheManagerEntityManagerFactoryDependsOnPostProcessor did not match due to @ConditionalOnClass did not find required class 'org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.189+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.190+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.191+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.HttpMessageConverter'
2023-05-04T10:49:25.191+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.195+09:00 TRACE 8776 --- [           main] ation$NotReactiveWebApplicationCondition : Condition HttpMessageConvertersAutoConfiguration.NotReactiveWebApplicationCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration matched due to NoneNestedConditions 0 matched 1 did not; NestedCondition on HttpMessageConvertersAutoConfiguration.NotReactiveWebApplicationCondition.ReactiveWebApplication did not find reactive web application classes
2023-05-04T10:49:25.195+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.195+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.195+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.195+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.196+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.StringHttpMessageConverter'
2023-05-04T10:49:25.196+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.196+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.196+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.196+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.197+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.197+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.197+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2XmlHttpMessageConverterConfiguration did not match due to @ConditionalOnClass did not find required class 'com.fasterxml.jackson.dataformat.xml.XmlMapper'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration matched due to @ConditionalOnProperty (spring.mvc.converters.preferred-json-mapper=jackson) matched
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.198+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.GsonHttpMessageConvertersConfiguration did not match due to @ConditionalOnClass did not find required class 'com.google.gson.Gson'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.JsonbHttpMessageConvertersConfiguration did not match due to @ConditionalOnClass did not find required class 'jakarta.json.bind.Jsonb'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.199+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.200+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.200+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.200+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration matched due to @ConditionalOnProperty (spring.sql.init.enabled) matched
2023-05-04T10:49:25.201+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.202+09:00 TRACE 8776 --- [           main] iguration$SqlInitializationModeCondition : Condition SqlInitializationAutoConfiguration.SqlInitializationModeCondition on org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration matched due to NoneNestedConditions 0 matched 1 did not; NestedCondition on SqlInitializationAutoConfiguration.SqlInitializationModeCondition.ModeIsNever @ConditionalOnProperty (spring.sql.init.mode=never) did not find property 'mode'
2023-05-04T10:49:25.202+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.202+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.202+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.202+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.sql.init.R2dbcInitializationConfiguration did not match due to @ConditionalOnClass did not find required classes 'io.r2dbc.spi.ConnectionFactory', 'org.springframework.r2dbc.connection.init.DatabasePopulator'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.sql.init.DataSourceInitializationConfiguration did not match due to @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.init.DatabasePopulator'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.204+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.client.RestTemplate'
2023-05-04T10:49:25.205+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] ation$NotReactiveWebApplicationCondition : Condition RestTemplateAutoConfiguration.NotReactiveWebApplicationCondition on org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration matched due to NoneNestedConditions 0 matched 1 did not; NestedCondition on RestTemplateAutoConfiguration.NotReactiveWebApplicationCondition.ReactiveWebApplication did not find reactive web application classes
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.206+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration matched due to @ConditionalOnWebApplication (required) found 'session' scope
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWarDeploymentCondition       : Condition OnWarDeploymentCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration matched due to @ConditionalOnWarDeployment the application is not deployed as a WAR file.
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.207+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.208+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$NettyWebServerFactoryCustomizerConfiguration did not match due to @ConditionalOnClass did not find required class 'reactor.netty.http.server.HttpServer'
2023-05-04T10:49:25.208+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.208+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$UndertowWebServerFactoryCustomizerConfiguration did not match due to @ConditionalOnClass did not find required classes 'io.undertow.Undertow', 'org.xnio.SslClientAuthMode'
2023-05-04T10:49:25.208+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$JettyWebServerFactoryCustomizerConfiguration did not match due to @ConditionalOnClass did not find required classes 'org.eclipse.jetty.server.Server', 'org.eclipse.jetty.util.Loader', 'org.eclipse.jetty.webapp.WebAppContext'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration matched due to @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.209+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.filter.CharacterEncodingFilter'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to @ConditionalOnProperty (server.servlet.encoding.enabled) matched
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.210+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.multipart.support.StandardServletMultipartResolver', 'jakarta.servlet.MultipartConfigElement'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to @ConditionalOnProperty (spring.servlet.multipart.enabled) matched
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.211+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.214+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration'
2023-05-04T10:49:25.217+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration#propertySourcesPlaceholderConfigurer matched due to @ConditionalOnMissingBean (types: org.springframework.context.support.PropertySourcesPlaceholderConfigurer; SearchStrategy: current) did not find any beans
2023-05-04T10:49:25.217+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration.propertySourcesPlaceholderConfigurer()
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'jakarta.websocket.server.ServerContainer'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration matched due to @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.tomcat.websocket.server.WsSci'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.218+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration#websocketServletWebServerCustomizer matched due to @ConditionalOnMissingBean (names: websocketServletWebServerCustomizer; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration.websocketServletWebServerCustomizer()
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRequest'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol'
2023-05-04T10:49:25.219+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.222+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat matched due to @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.server.ServletWebServerFactory; SearchStrategy: current) did not find any beans
2023-05-04T10:49:25.222+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.222+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat'
2023-05-04T10:49:25.222+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat.tomcatServletWebServerFactory()
2023-05-04T10:49:25.223+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.223+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration.servletWebServerFactoryCustomizer()
2023-05-04T10:49:25.223+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration#tomcatServletWebServerFactoryCustomizer matched due to @ConditionalOnClass found required class 'org.apache.catalina.startup.Tomcat'
2023-05-04T10:49:25.223+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.223+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration.tomcatServletWebServerFactoryCustomizer()
2023-05-04T10:49:25.232+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet'
2023-05-04T10:49:25.232+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] n$DispatcherServletRegistrationCondition : Condition DispatcherServletAutoConfiguration.DispatcherServletRegistrationCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration matched due to DispatcherServlet Registration did not find servlet registration bean
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] ration$DefaultDispatcherServletCondition : Condition DispatcherServletAutoConfiguration.DefaultDispatcherServletCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration matched due to Default DispatcherServlet did not find dispatcher servlet beans
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.233+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration'
2023-05-04T10:49:25.234+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration.dispatcherServlet()
2023-05-04T10:49:25.234+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration#multipartResolver did not match due to @ConditionalOnBean (types: org.springframework.web.multipart.MultipartResolver; SearchStrategy: all) did not find any beans of type org.springframework.web.multipart.MultipartResolver
2023-05-04T10:49:25.234+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.235+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration'
2023-05-04T10:49:25.236+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration#dispatcherServletRegistration matched due to @ConditionalOnBean (names: dispatcherServlet types: org.springframework.web.servlet.DispatcherServlet; SearchStrategy: all) found bean 'dispatcherServlet'
2023-05-04T10:49:25.236+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.236+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration.dispatcherServletRegistration()
2023-05-04T10:49:25.236+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration'
2023-05-04T10:49:25.236+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor'
2023-05-04T10:49:25.237+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.237+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.238+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration#taskExecutorBuilder matched due to @ConditionalOnMissingBean (types: org.springframework.boot.task.TaskExecutorBuilder; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.238+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.239+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration.taskExecutorBuilder()
2023-05-04T10:49:25.239+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration#applicationTaskExecutor matched due to @ConditionalOnMissingBean (types: java.util.concurrent.Executor; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.239+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.239+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Alias definition 'taskExecutor' registered for name 'applicationTaskExecutor'
2023-05-04T10:49:25.239+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration.applicationTaskExecutor()
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet'
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration matched due to @ConditionalOnProperty (server.error.whitelabel.enabled) matched
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.240+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.template.TemplateAvailabilityProvider] names: [org.springframework.boot.autoconfigure.freemarker.FreeMarkerTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.mustache.MustacheTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.thymeleaf.ThymeleafTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.web.servlet.JspTemplateAvailabilityProvider]
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] figuration$ErrorTemplateMissingCondition : Condition ErrorMvcAutoConfiguration.ErrorTemplateMissingCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration matched due to ErrorTemplate Missing did not find error template view
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration#defaultErrorView matched due to @ConditionalOnMissingBean (names: error; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.241+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration.error()
2023-05-04T10:49:25.243+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration#beanNameViewResolver matched due to @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.BeanNameViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.243+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.243+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration.beanNameViewResolver()
2023-05-04T10:49:25.243+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration'
2023-05-04T10:49:25.244+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration#conventionErrorViewResolver matched due to @ConditionalOnBean (types: org.springframework.web.servlet.DispatcherServlet; SearchStrategy: all) found bean 'dispatcherServlet'; @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.web.servlet.error.ErrorViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.244+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.244+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration#conventionErrorViewResolver matched due to @ConditionalOnBean (types: org.springframework.web.servlet.DispatcherServlet; SearchStrategy: all) found bean 'dispatcherServlet'; @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.web.servlet.error.ErrorViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.244+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.244+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration.conventionErrorViewResolver()
2023-05-04T10:49:25.245+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.246+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration#errorAttributes matched due to @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.error.ErrorAttributes; SearchStrategy: current) did not find any beans
2023-05-04T10:49:25.246+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.246+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration.errorAttributes()
2023-05-04T10:49:25.247+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration#basicErrorController matched due to @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.error.ErrorController; SearchStrategy: current) did not find any beans
2023-05-04T10:49:25.247+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.247+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration.basicErrorController()
2023-05-04T10:49:25.247+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration.errorPageCustomizer()
2023-05-04T10:49:25.247+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration.preserveErrorControllerTargetClassPostProcessor()
2023-05-04T10:49:25.248+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer'
2023-05-04T10:49:25.248+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.248+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.248+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.249+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration matched due to @ConditionalOnMissingBean (types: org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.249+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.249+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.249+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.requestMappingHandlerAdapter()
2023-05-04T10:49:25.249+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.welcomePageHandlerMapping()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration#localeResolver matched due to @ConditionalOnMissingBean (names: localeResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.localeResolver()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration#themeResolver matched due to @ConditionalOnMissingBean (names: themeResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.themeResolver()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration#flashMapManager matched due to @ConditionalOnMissingBean (names: flashMapManager; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.flashMapManager()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcConversionService()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcValidator()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcContentNegotiationManager()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.requestMappingHandlerMapping()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcPatternParser()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcUrlPathHelper()
2023-05-04T10:49:25.250+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcPathMatcher()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.viewControllerHandlerMapping()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.beanNameHandlerMapping()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.routerFunctionMapping()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.resourceHandlerMapping()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcResourceUrlProvider()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.defaultServletHandlerMapping()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.handlerFunctionAdapter()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcUriComponentsContributor()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.httpRequestHandlerAdapter()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.simpleControllerHandlerAdapter()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.handlerExceptionResolver()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcViewResolver()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.mvcHandlerMappingIntrospector()
2023-05-04T10:49:25.251+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration.viewNameTranslator()
2023-05-04T10:49:25.252+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.266+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#defaultViewResolver matched due to @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.InternalResourceViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.266+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.266+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter.defaultViewResolver()
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#beanNameViewResolver did not match due to @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.BeanNameViewResolver; SearchStrategy: all) found beans of type 'org.springframework.web.servlet.view.BeanNameViewResolver' beanNameViewResolver
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#viewResolver matched due to @ConditionalOnBean (types: org.springframework.web.servlet.ViewResolver; SearchStrategy: all) found beans 'defaultViewResolver', 'beanNameViewResolver', 'mvcViewResolver'; @ConditionalOnMissingBean (names: viewResolver types: org.springframework.web.servlet.view.ContentNegotiatingViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#viewResolver matched due to @ConditionalOnBean (types: org.springframework.web.servlet.ViewResolver; SearchStrategy: all) found beans 'defaultViewResolver', 'beanNameViewResolver', 'mvcViewResolver'; @ConditionalOnMissingBean (names: viewResolver types: org.springframework.web.servlet.view.ContentNegotiatingViewResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.269+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter.viewResolver()
2023-05-04T10:49:25.271+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#requestContextFilter matched due to @ConditionalOnMissingBean (types: org.springframework.web.context.request.RequestContextListener,org.springframework.web.filter.RequestContextFilter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.271+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.271+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter#requestContextFilter matched due to @ConditionalOnMissingBean (types: org.springframework.web.context.request.RequestContextListener,org.springframework.web.filter.RequestContextFilter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.271+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.271+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter.requestContextFilter()
2023-05-04T10:49:25.272+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration'
2023-05-04T10:49:25.272+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration#hiddenHttpMethodFilter did not match due to @ConditionalOnProperty (spring.mvc.hiddenmethod.filter.enabled) did not find property 'enabled'
2023-05-04T10:49:25.272+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.272+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration#formContentFilter matched due to @ConditionalOnProperty (spring.mvc.formcontent.filter.enabled) matched
2023-05-04T10:49:25.272+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.273+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration#formContentFilter matched due to @ConditionalOnMissingBean (types: org.springframework.web.filter.FormContentFilter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.273+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.273+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration.formContentFilter()
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration matched due to @ConditionalOnProperty (spring.aop.auto=true) matched
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration matched due to @ConditionalOnMissingClass did not find unwanted class 'org.aspectj.weaver.Advice'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration matched due to @ConditionalOnProperty (spring.aop.proxy-target-class=true) matched
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration.forceAutoProxyCreatorToUseClassProxying()
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration'
2023-05-04T10:49:25.274+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration'
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration#applicationAvailability matched due to @ConditionalOnMissingBean (types: org.springframework.boot.availability.ApplicationAvailability; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration.applicationAvailability()
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper'
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.276+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.277+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration'
2023-05-04T10:49:25.277+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration.standardJacksonObjectMapperBuilderCustomizer()
2023-05-04T10:49:25.277+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.277+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.277+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration'
2023-05-04T10:49:25.278+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration#jacksonObjectMapperBuilder matched due to @ConditionalOnMissingBean (types: org.springframework.http.converter.json.Jackson2ObjectMapperBuilder; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.278+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.278+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration.jacksonObjectMapperBuilder()
2023-05-04T10:49:25.279+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.module.paramnames.ParameterNamesModule'
2023-05-04T10:49:25.279+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.279+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration#parameterNamesModule matched due to @ConditionalOnMissingBean (types: com.fasterxml.jackson.module.paramnames.ParameterNamesModule; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration.parameterNamesModule()
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration#jacksonObjectMapper matched due to @ConditionalOnMissingBean (types: com.fasterxml.jackson.databind.ObjectMapper; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.280+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration.jacksonObjectMapper()
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration'
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration.jsonMixinModuleEntries()
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration.jsonMixinModule()
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration'
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration.jsonComponentModule()
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.cache.CacheManager'
2023-05-04T10:49:25.281+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration did not match due to @ConditionalOnBean (types: org.springframework.cache.interceptor.CacheAspectSupport; SearchStrategy: all) did not find any beans of type org.springframework.cache.interceptor.CacheAspectSupport
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration'
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration'
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration#defaultLifecycleProcessor matched due to @ConditionalOnMissingBean (names: lifecycleProcessor; SearchStrategy: current) did not find any beans
2023-05-04T10:49:25.283+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration.lifecycleProcessor()
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.HttpMessageConverter'
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.http.converter.StringHttpMessageConverter'
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.284+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration'
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration#stringHttpMessageConverter matched due to @ConditionalOnMissingBean (types: org.springframework.http.converter.StringHttpMessageConverter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration.stringHttpMessageConverter()
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration matched due to @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper'
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration matched due to @ConditionalOnProperty (spring.mvc.converters.preferred-json-mapper=jackson) matched
2023-05-04T10:49:25.285+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration matched due to @ConditionalOnBean (types: com.fasterxml.jackson.databind.ObjectMapper; SearchStrategy: all) found bean 'jacksonObjectMapper'
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration'
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration#mappingJackson2HttpMessageConverter matched due to @ConditionalOnMissingBean (types: org.springframework.http.converter.json.MappingJackson2HttpMessageConverter ignored: org.springframework.hateoas.server.mvc.TypeConstrainedMappingJackson2HttpMessageConverter,org.springframework.data.rest.webmvc.alps.AlpsJsonHttpMessageConverter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration.mappingJackson2HttpMessageConverter()
2023-05-04T10:49:25.286+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration'
2023-05-04T10:49:25.287+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration'
2023-05-04T10:49:25.288+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration#messageConverters matched due to @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.http.HttpMessageConverters; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.288+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.288+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration.messageConverters()
2023-05-04T10:49:25.288+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] figuration$GitResourceAvailableCondition : Condition ProjectInfoAutoConfiguration.GitResourceAvailableCondition on org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration#gitProperties did not match due to GitResource did not find git info at classpath:git.properties
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'configurationProperties'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'servletConfigInitParams'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'servletContextInitParams'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'systemProperties'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'systemEnvironment'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'spring.info.build.location:classpath:META-INF/build-info.properties' in PropertySource 'random'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Could not find key 'spring.info.build.location:classpath:META-INF/build-info.properties' in any property source
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] o.s.util.PropertyPlaceholderHelper       : Resolved placeholder 'spring.info.build.location:classpath:META-INF/build-info.properties'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnResourceCondition    : Condition OnResourceCondition on org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration#buildProperties did not match due to @ConditionalOnResource did not find resource '${spring.info.build.location:classpath:META-INF/build-info.properties}'
2023-05-04T10:49:25.289+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.290+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration matched due to @ConditionalOnProperty (spring.sql.init.enabled) matched
2023-05-04T10:49:25.290+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.291+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration'
2023-05-04T10:49:25.291+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler'
2023-05-04T10:49:25.291+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.291+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration'
2023-05-04T10:49:25.292+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration#taskScheduler did not match due to @ConditionalOnBean (names: org.springframework.context.annotation.internalScheduledAnnotationProcessor; SearchStrategy: all) did not find any beans named org.springframework.context.annotation.internalScheduledAnnotationProcessor
2023-05-04T10:49:25.292+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.292+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration#scheduledBeanLazyInitializationExcludeFilter did not match due to @ConditionalOnBean (names: org.springframework.context.annotation.internalScheduledAnnotationProcessor; SearchStrategy: all) did not find any beans named org.springframework.context.annotation.internalScheduledAnnotationProcessor
2023-05-04T10:49:25.292+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration#taskSchedulerBuilder matched due to @ConditionalOnMissingBean (types: org.springframework.boot.task.TaskSchedulerBuilder; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration.taskSchedulerBuilder()
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.client.RestTemplate'
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.293+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration'
2023-05-04T10:49:25.294+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration#restTemplateBuilderConfigurer matched due to @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.web.client.RestTemplateBuilderConfigurer; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.294+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.294+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration.restTemplateBuilderConfigurer()
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration#restTemplateBuilder matched due to @ConditionalOnMissingBean (types: org.springframework.boot.web.client.RestTemplateBuilder; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration.restTemplateBuilder()
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration matched due to @ConditionalOnWebApplication (required) found 'session' scope
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWarDeploymentCondition       : Condition OnWarDeploymentCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration matched due to @ConditionalOnWarDeployment the application is not deployed as a WAR file.
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration matched due to @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration'
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration.tomcatWebServerFactoryCustomizer()
2023-05-04T10:49:25.295+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration'
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to @ConditionalOnClass found required class 'org.springframework.web.filter.CharacterEncodingFilter'
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration matched due to @ConditionalOnProperty (server.servlet.encoding.enabled) matched
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.296+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.297+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration#characterEncodingFilter matched due to @ConditionalOnMissingBean (types: org.springframework.web.filter.CharacterEncodingFilter; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.297+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration.characterEncodingFilter()
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration.localeCharsetMappingsCustomizer()
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnClassCondition       : Condition OnClassCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.multipart.support.StandardServletMultipartResolver', 'jakarta.servlet.MultipartConfigElement'
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.a.c.OnWebApplicationCondition      : Condition OnWebApplicationCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to found 'session' scope
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnPropertyCondition    : Condition OnPropertyCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration matched due to @ConditionalOnProperty (spring.servlet.multipart.enabled) matched
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.298+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registered bean definition for imported class 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.299+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration#multipartConfigElement matched due to @ConditionalOnMissingBean (types: jakarta.servlet.MultipartConfigElement; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.299+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.300+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration.multipartConfigElement()
2023-05-04T10:49:25.300+09:00 TRACE 8776 --- [           main] o.s.b.a.condition.OnBeanCondition        : Condition OnBeanCondition on org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration#multipartResolver matched due to @ConditionalOnMissingBean (types: org.springframework.web.multipart.MultipartResolver; SearchStrategy: all) did not find any beans
2023-05-04T10:49:25.300+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'autoConfigurationReport'
2023-05-04T10:49:25.300+09:00 TRACE 8776 --- [           main] a.ConfigurationClassBeanDefinitionReader : Registering bean definition for @Bean method org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration.multipartResolver()
2023-05-04T10:49:25.350+09:00 TRACE 8776 --- [           main] o.s.c.a.ConfigurationClassEnhancer       : Successfully enhanced com.example.demo.DemoApplication; enhanced class name is: com.example.demo.DemoApplication$$SpringCGLIB$$0
2023-05-04T10:49:25.350+09:00 TRACE 8776 --- [           main] o.s.c.a.ConfigurationClassPostProcessor  : Replacing bean definition 'demoApplication' existing class 'com.example.demo.DemoApplication' with enhanced class 'com.example.demo.DemoApplication$$SpringCGLIB$$0'
2023-05-04T10:49:25.351+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'propertySourcesPlaceholderConfigurer'
2023-05-04T10:49:25.351+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'propertySourcesPlaceholderConfigurer'
2023-05-04T10:49:25.353+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'propertySourcesPlaceholderConfigurer'
2023-05-04T10:49:25.354+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.sql.init.dependency.DatabaseInitializationDependencyConfigurer$DependsOnDatabaseInitializationPostProcessor'
2023-05-04T10:49:25.354+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.sql.init.dependency.DatabaseInitializationDependencyConfigurer$DependsOnDatabaseInitializationPostProcessor'
2023-05-04T10:49:25.354+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.sql.init.dependency.DatabaseInitializationDependencyConfigurer$DependsOnDatabaseInitializationPostProcessor'
2023-05-04T10:49:25.354+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.sql.init.dependency.DatabaseInitializerDetector] names: [org.springframework.boot.autoconfigure.flyway.FlywayMigrationInitializerDatabaseInitializerDetector, org.springframework.boot.flyway.FlywayDatabaseInitializerDetector, org.springframework.boot.jdbc.init.DataSourceScriptDatabaseInitializerDetector, org.springframework.boot.liquibase.LiquibaseDatabaseInitializerDetector, org.springframework.boot.orm.jpa.JpaDatabaseInitializerDetector, org.springframework.boot.r2dbc.init.R2dbcScriptDatabaseInitializerDetector]
2023-05-04T10:49:25.357+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.context.event.internalEventListenerProcessor'
2023-05-04T10:49:25.357+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.context.event.internalEventListenerProcessor'
2023-05-04T10:49:25.357+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.context.event.internalEventListenerProcessor'
2023-05-04T10:49:25.358+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'preserveErrorControllerTargetClassPostProcessor'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'preserveErrorControllerTargetClassPostProcessor'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'preserveErrorControllerTargetClassPostProcessor'
2023-05-04T10:49:25.358+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'forceAutoProxyCreatorToUseClassProxying'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'forceAutoProxyCreatorToUseClassProxying'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'forceAutoProxyCreatorToUseClassProxying'
2023-05-04T10:49:25.358+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.context.event.internalEventListenerFactory'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.context.event.internalEventListenerFactory'
2023-05-04T10:49:25.358+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.context.event.internalEventListenerFactory'
2023-05-04T10:49:25.361+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.context.annotation.internalAutowiredAnnotationProcessor'
2023-05-04T10:49:25.361+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.context.annotation.internalAutowiredAnnotationProcessor'
2023-05-04T10:49:25.362+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.context.annotation.internalAutowiredAnnotationProcessor'
2023-05-04T10:49:25.362+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.context.annotation.internalCommonAnnotationProcessor'
2023-05-04T10:49:25.362+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.context.annotation.internalCommonAnnotationProcessor'
2023-05-04T10:49:25.363+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.context.annotation.internalCommonAnnotationProcessor'
2023-05-04T10:49:25.363+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor'
2023-05-04T10:49:25.363+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor'
2023-05-04T10:49:25.363+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor'
2023-05-04T10:49:25.363+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.context.internalConfigurationPropertiesBinder'
2023-05-04T10:49:25.363+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.context.internalConfigurationPropertiesBinder'
2023-05-04T10:49:25.364+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'propertySourcesPlaceholderConfigurer'
2023-05-04T10:49:25.364+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.context.internalConfigurationPropertiesBinder'
2023-05-04T10:49:25.364+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor'
2023-05-04T10:49:25.364+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.aop.config.internalAutoProxyCreator'
2023-05-04T10:49:25.364+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.aop.config.internalAutoProxyCreator'
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Getting BeanInfo for class [org.springframework.aop.framework.autoproxy.InfrastructureAdvisorAutoProxyCreator]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Caching PropertyDescriptors for class [org.springframework.aop.framework.autoproxy.InfrastructureAdvisorAutoProxyCreator]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'advisorAdapterRegistry' of type [org.springframework.aop.framework.adapter.AdvisorAdapterRegistry]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'applyCommonInterceptorsFirst' of type [boolean]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'beanClassLoader' of type [java.lang.ClassLoader]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'beanFactory' of type [org.springframework.beans.factory.BeanFactory]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'class' of type [java.lang.Class]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'customTargetSourceCreators' of type [[Lorg.springframework.aop.framework.autoproxy.TargetSourceCreator;]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'exposeProxy' of type [boolean]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'frozen' of type [boolean]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'interceptorNames' of type [[Ljava.lang.String;]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'opaque' of type [boolean]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'optimize' of type [boolean]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'order' of type [int]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'proxyClassLoader' of type [java.lang.ClassLoader]
2023-05-04T10:49:25.371+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'proxyTargetClass' of type [boolean]
2023-05-04T10:49:25.373+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.aop.config.internalAutoProxyCreator'
2023-05-04T10:49:25.373+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'webServerFactoryCustomizerBeanPostProcessor'
2023-05-04T10:49:25.373+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'webServerFactoryCustomizerBeanPostProcessor'
2023-05-04T10:49:25.373+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'webServerFactoryCustomizerBeanPostProcessor'
2023-05-04T10:49:25.373+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'errorPageRegistrarBeanPostProcessor'
2023-05-04T10:49:25.373+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'errorPageRegistrarBeanPostProcessor'
2023-05-04T10:49:25.373+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'errorPageRegistrarBeanPostProcessor'
2023-05-04T10:49:25.374+09:00 TRACE 8776 --- [           main] ConfigServletWebServerApplicationContext : No 'messageSource' bean, using [Empty MessageSource]
2023-05-04T10:49:25.374+09:00 TRACE 8776 --- [           main] ConfigServletWebServerApplicationContext : No 'applicationEventMulticaster' bean, using [SimpleApplicationEventMulticaster]
2023-05-04T10:49:25.375+09:00 DEBUG 8776 --- [           main] o.s.u.c.s.UiApplicationContextUtils      : Unable to locate ThemeSource with name 'themeSource': using default [org.springframework.ui.context.support.ResourceBundleThemeSource@159e366]
2023-05-04T10:49:25.375+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'tomcatServletWebServerFactory'
2023-05-04T10:49:25.375+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'tomcatServletWebServerFactory'
2023-05-04T10:49:25.376+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat'
2023-05-04T10:49:25.376+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat'
2023-05-04T10:49:25.376+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat'
2023-05-04T10:49:25.398+09:00 DEBUG 8776 --- [           main] o.a.catalina.core.AprLifecycleListener   : The Apache Tomcat Native library could not be found using names [tcnative-2, libtcnative-2, tcnative-1, libtcnative-1] on the java.library.path [/Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.]. The errors reported were [Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/libtcnative-2.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/liblibtcnative-2.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/libtcnative-1.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/liblibtcnative-1.dylib, no tcnative-2 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no libtcnative-2 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no tcnative-1 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no libtcnative-1 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.]

org.apache.tomcat.jni.LibraryNotFoundError: Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/libtcnative-2.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/liblibtcnative-2.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/libtcnative-1.dylib, Can't load library: /Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/bin/liblibtcnative-1.dylib, no tcnative-2 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no libtcnative-2 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no tcnative-1 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:., no libtcnative-1 in java.library.path: /Users/iolo/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.
        at org.apache.tomcat.jni.Library.<init>(Library.java:91) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.apache.tomcat.jni.Library.initialize(Library.java:146) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.apache.catalina.core.AprLifecycleListener.init(AprLifecycleListener.java:193) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.apache.catalina.core.AprLifecycleListener.isAprAvailable(AprLifecycleListener.java:107) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.springframework.boot.web.embedded.tomcat.TomcatServletWebServerFactory.getDefaultServerLifecycleListeners(TomcatServletWebServerFactory.java:181) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.web.embedded.tomcat.TomcatServletWebServerFactory.<init>(TomcatServletWebServerFactory.java:128) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat.tomcatServletWebServerFactory(ServletWebServerFactoryConfiguration.java:73) ~[spring-boot-autoconfigure-3.0.6.jar:3.0.6]
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method) ~[na:na]
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77) ~[na:na]
        at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43) ~[na:na]
        at java.base/java.lang.reflect.Method.invoke(Method.java:568) ~[na:na]
        at org.springframework.beans.factory.support.SimpleInstantiationStrategy.instantiate(SimpleInstantiationStrategy.java:139) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.ConstructorResolver.instantiate(ConstructorResolver.java:655) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.ConstructorResolver.instantiateUsingFactoryMethod(ConstructorResolver.java:647) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.instantiateUsingFactoryMethod(AbstractAutowireCapableBeanFactory.java:1332) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:1162) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:560) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:520) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractBeanFactory.lambda$doGetBean$0(AbstractBeanFactory.java:326) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:234) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:324) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:205) ~[spring-beans-6.0.8.jar:6.0.8]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.getWebServerFactory(ServletWebServerApplicationContext.java:218) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.createWebServer(ServletWebServerApplicationContext.java:181) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.onRefresh(ServletWebServerApplicationContext.java:161) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:578) ~[spring-context-6.0.8.jar:6.0.8]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.refresh(ServletWebServerApplicationContext.java:146) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.refresh(SpringApplication.java:732) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.refreshContext(SpringApplication.java:434) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:310) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1304) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1293) ~[spring-boot-3.0.6.jar:3.0.6]
        at com.example.demo.DemoApplication.main(DemoApplication.java:17) ~[main/:na]

2023-05-04T10:49:25.407+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'websocketServletWebServerCustomizer'
2023-05-04T10:49:25.407+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'websocketServletWebServerCustomizer'
2023-05-04T10:49:25.407+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration'
2023-05-04T10:49:25.407+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration'
2023-05-04T10:49:25.407+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration'
2023-05-04T10:49:25.408+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'websocketServletWebServerCustomizer'
2023-05-04T10:49:25.408+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'servletWebServerFactoryCustomizer'
2023-05-04T10:49:25.408+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'servletWebServerFactoryCustomizer'
2023-05-04T10:49:25.408+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.408+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.410+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.410+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.410+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.415+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.415+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.415+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.423+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.424+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'servletWebServerFactoryCustomizer' via factory method to bean named 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.424+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'servletWebServerFactoryCustomizer'
2023-05-04T10:49:25.424+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'tomcatServletWebServerFactoryCustomizer'
2023-05-04T10:49:25.424+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'tomcatServletWebServerFactoryCustomizer'
2023-05-04T10:49:25.424+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.424+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.424+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'tomcatServletWebServerFactoryCustomizer' via factory method to bean named 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'tomcatServletWebServerFactoryCustomizer'
2023-05-04T10:49:25.425+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'tomcatWebServerFactoryCustomizer'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'tomcatWebServerFactoryCustomizer'
2023-05-04T10:49:25.425+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'environment'
2023-05-04T10:49:25.425+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.425+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'tomcatWebServerFactoryCustomizer' via factory method to bean named 'environment'
2023-05-04T10:49:25.425+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'tomcatWebServerFactoryCustomizer' via factory method to bean named 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.426+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'tomcatWebServerFactoryCustomizer'
2023-05-04T10:49:25.426+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'localeCharsetMappingsCustomizer'
2023-05-04T10:49:25.426+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'localeCharsetMappingsCustomizer'
2023-05-04T10:49:25.426+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.426+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.427+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.427+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration' via constructor to bean named 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.428+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.428+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'localeCharsetMappingsCustomizer'
2023-05-04T10:49:25.441+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'errorPageCustomizer'
2023-05-04T10:49:25.441+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'errorPageCustomizer'
2023-05-04T10:49:25.441+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.441+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.441+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.441+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration' via constructor to bean named 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.442+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'dispatcherServletRegistration'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'dispatcherServletRegistration'
2023-05-04T10:49:25.442+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration'
2023-05-04T10:49:25.442+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'dispatcherServlet'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'dispatcherServlet'
2023-05-04T10:49:25.442+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration'
2023-05-04T10:49:25.442+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration'
2023-05-04T10:49:25.443+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.443+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.443+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.445+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.445+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'dispatcherServlet' via factory method to bean named 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.450+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'dispatcherServlet'
2023-05-04T10:49:25.451+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.451+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'dispatcherServletRegistration' via factory method to bean named 'dispatcherServlet'
2023-05-04T10:49:25.451+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'dispatcherServletRegistration' via factory method to bean named 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.451+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'multipartConfigElement'
2023-05-04T10:49:25.451+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'multipartConfigElement'
2023-05-04T10:49:25.451+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.451+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.451+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties'
2023-05-04T10:49:25.452+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties'
2023-05-04T10:49:25.452+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.453+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties'
2023-05-04T10:49:25.453+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration' via constructor to bean named 'spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties'
2023-05-04T10:49:25.454+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.454+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'multipartConfigElement'
2023-05-04T10:49:25.456+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'dispatcherServletRegistration'
2023-05-04T10:49:25.456+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'errorPageCustomizer' via factory method to bean named 'dispatcherServletRegistration'
2023-05-04T10:49:25.456+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'errorPageCustomizer'
2023-05-04T10:49:25.456+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'tomcatServletWebServerFactory'
2023-05-04T10:49:25.463+09:00 DEBUG 8776 --- [           main] o.apache.tomcat.util.compat.Jre19Compat  : Class not found so assuming code is running on a pre-Java 19 JVM

java.lang.ClassNotFoundException: java.lang.WrongThreadException
        at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641) ~[na:na]
        at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188) ~[na:na]
        at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:520) ~[na:na]
        at java.base/java.lang.Class.forName0(Native Method) ~[na:na]
        at java.base/java.lang.Class.forName(Class.java:375) ~[na:na]
        at org.apache.tomcat.util.compat.Jre19Compat.<clinit>(Jre19Compat.java:37) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.apache.tomcat.util.compat.JreCompat.<clinit>(JreCompat.java:53) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.apache.catalina.startup.Tomcat.<clinit>(Tomcat.java:1276) ~[tomcat-embed-core-10.1.8.jar:10.1.8]
        at org.springframework.boot.web.embedded.tomcat.TomcatServletWebServerFactory.getWebServer(TomcatServletWebServerFactory.java:193) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.createWebServer(ServletWebServerApplicationContext.java:183) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.onRefresh(ServletWebServerApplicationContext.java:161) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:578) ~[spring-context-6.0.8.jar:6.0.8]
        at org.springframework.boot.web.servlet.context.ServletWebServerApplicationContext.refresh(ServletWebServerApplicationContext.java:146) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.refresh(SpringApplication.java:732) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.refreshContext(SpringApplication.java:434) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:310) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1304) ~[spring-boot-3.0.6.jar:3.0.6]
        at org.springframework.boot.SpringApplication.run(SpringApplication.java:1293) ~[spring-boot-3.0.6.jar:3.0.6]
        at com.example.demo.DemoApplication.main(DemoApplication.java:17) ~[main/:na]

2023-05-04T10:49:25.492+09:00 DEBUG 8776 --- [           main] o.apache.tomcat.util.IntrospectionUtils  : IntrospectionUtils: setProperty(class org.apache.coyote.http11.Http11NioProtocol port=8080)
2023-05-04T10:49:25.497+09:00 DEBUG 8776 --- [           main] o.apache.tomcat.util.IntrospectionUtils  : IntrospectionUtils: setProperty(class org.apache.coyote.http11.Http11NioProtocol bindOnInit=false)
2023-05-04T10:49:25.497+09:00 DEBUG 8776 --- [           main] org.apache.tomcat.util.net.NioEndpoint   : Set [bindOnInit] to [false]
2023-05-04T10:49:25.497+09:00 DEBUG 8776 --- [           main] o.apache.tomcat.util.IntrospectionUtils  : IntrospectionUtils: setProperty(class org.apache.tomcat.util.net.NioEndpoint bindOnInit=false)
2023-05-04T10:49:25.504+09:00 DEBUG 8776 --- [           main] org.apache.catalina.core.ContainerBase   : Add child StandardHost[localhost] StandardEngine[Tomcat]
2023-05-04T10:49:25.505+09:00 DEBUG 8776 --- [           main] .s.b.w.e.t.TomcatServletWebServerFactory : Code archive: /Users/iolo/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot/3.0.6/95ac2c7aa28fcdef587b2c4f554016f8b9af624/spring-boot-3.0.6.jar
2023-05-04T10:49:25.505+09:00 DEBUG 8776 --- [           main] .s.b.w.e.t.TomcatServletWebServerFactory : Code archive: /Users/iolo/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot/3.0.6/95ac2c7aa28fcdef587b2c4f554016f8b9af624/spring-boot-3.0.6.jar
2023-05-04T10:49:25.505+09:00 DEBUG 8776 --- [           main] .s.b.w.e.t.TomcatServletWebServerFactory : None of the document roots [src/main/webapp, public, static] point to a directory and will be ignored.
2023-05-04T10:49:25.515+09:00 DEBUG 8776 --- [           main] org.apache.catalina.core.ContainerBase   : Add child TomcatEmbeddedContext[] StandardEngine[Tomcat].StandardHost[localhost]
2023-05-04T10:49:25.517+09:00  INFO 8776 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2023-05-04T10:49:25.523+09:00  INFO 8776 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2023-05-04T10:49:25.523+09:00  INFO 8776 --- [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.8]
2023-05-04T10:49:25.524+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Starting ROOT
2023-05-04T10:49:25.530+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Configuring default Resources
2023-05-04T10:49:25.536+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Processing standard container startup
2023-05-04T10:49:25.536+09:00 DEBUG 8776 --- [           main] o.apache.catalina.loader.WebappLoader    : Starting this Loader
2023-05-04T10:49:25.568+09:00 DEBUG 8776 --- [           main] o.a.c.authenticator.AuthenticatorBase    : No SingleSignOn Valve is present
2023-05-04T10:49:25.568+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : No manager found. Checking if cluster manager should be used. Cluster configured: [false], Application distributable: [false]
2023-05-04T10:49:25.572+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Configured a manager of class [org.apache.catalina.session.StandardManager]
2023-05-04T10:49:25.577+09:00  INFO 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2023-05-04T10:49:25.577+09:00 DEBUG 8776 --- [           main] w.s.c.ServletWebServerApplicationContext : Published root WebApplicationContext as ServletContext attribute with name [org.springframework.web.context.WebApplicationContext.ROOT]
2023-05-04T10:49:25.578+09:00  INFO 8776 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 567 ms
2023-05-04T10:49:25.578+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Registering scope 'application' with implementation [org.springframework.web.context.support.ServletContextScope@11a00961]
2023-05-04T10:49:25.579+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'dispatcherServletRegistration'
2023-05-04T10:49:25.581+09:00 TRACE 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Added existing Servlet initializer bean 'dispatcherServletRegistration'; order=2147483647, resource=class path resource [org/springframework/boot/autoconfigure/web/servlet/DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration.class]
2023-05-04T10:49:25.581+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'multipartConfigElement'
2023-05-04T10:49:25.582+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'dispatcherServlet'
2023-05-04T10:49:25.582+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'requestContextFilter'
2023-05-04T10:49:25.582+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'requestContextFilter'
2023-05-04T10:49:25.583+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'requestContextFilter'
2023-05-04T10:49:25.583+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'requestContextFilter'
2023-05-04T10:49:25.583+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'formContentFilter'
2023-05-04T10:49:25.583+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'formContentFilter'
2023-05-04T10:49:25.583+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration'
2023-05-04T10:49:25.583+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration'
2023-05-04T10:49:25.584+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration'
2023-05-04T10:49:25.584+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'formContentFilter'
2023-05-04T10:49:25.584+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'formContentFilter'
2023-05-04T10:49:25.584+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'characterEncodingFilter'
2023-05-04T10:49:25.584+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'characterEncodingFilter'
2023-05-04T10:49:25.584+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.585+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'characterEncodingFilter'
2023-05-04T10:49:25.585+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'characterEncodingFilter'
2023-05-04T10:49:25.585+09:00 TRACE 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Created Filter initializer for bean 'characterEncodingFilter'; order=-2147483648, resource=class path resource [org/springframework/boot/autoconfigure/web/servlet/HttpEncodingAutoConfiguration.class]
2023-05-04T10:49:25.585+09:00 TRACE 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Created Filter initializer for bean 'formContentFilter'; order=-9900, resource=class path resource [org/springframework/boot/autoconfigure/web/servlet/WebMvcAutoConfiguration.class]
2023-05-04T10:49:25.585+09:00 TRACE 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Created Filter initializer for bean 'requestContextFilter'; order=-105, resource=class path resource [org/springframework/boot/autoconfigure/web/servlet/WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter.class]
2023-05-04T10:49:25.587+09:00 DEBUG 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Mapping filters: characterEncodingFilter urls=[/*] order=-2147483648, formContentFilter urls=[/*] order=-9900, requestContextFilter urls=[/*] order=-105
2023-05-04T10:49:25.587+09:00 DEBUG 8776 --- [           main] o.s.b.w.s.ServletContextInitializerBeans : Mapping servlets: dispatcherServlet urls=[/]
2023-05-04T10:49:25.588+09:00 DEBUG 8776 --- [           main] org.apache.catalina.core.ContainerBase   : Add child StandardWrapper[dispatcherServlet] StandardEngine[Tomcat].StandardHost[localhost].TomcatEmbeddedContext[]
2023-05-04T10:49:25.599+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Configuring application event listeners
2023-05-04T10:49:25.599+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Sending application start events
2023-05-04T10:49:25.601+09:00 DEBUG 8776 --- [           main] o.a.catalina.session.StandardManager     : Start: Loading persisted sessions
2023-05-04T10:49:25.601+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Starting filters
2023-05-04T10:49:25.601+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       :  Starting filter 'requestContextFilter'
2023-05-04T10:49:25.603+09:00 DEBUG 8776 --- [           main] o.s.b.w.s.f.OrderedRequestContextFilter  : Filter 'requestContextFilter' configured for use
2023-05-04T10:49:25.604+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       :  Starting filter 'Tomcat WebSocket (JSR356) Filter'
2023-05-04T10:49:25.604+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       :  Starting filter 'characterEncodingFilter'
2023-05-04T10:49:25.604+09:00 DEBUG 8776 --- [           main] s.b.w.s.f.OrderedCharacterEncodingFilter : Filter 'characterEncodingFilter' configured for use
2023-05-04T10:49:25.604+09:00 DEBUG 8776 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       :  Starting filter 'formContentFilter'
2023-05-04T10:49:25.605+09:00 DEBUG 8776 --- [           main] o.s.b.w.s.f.OrderedFormContentFilter     : Filter 'formContentFilter' configured for use
2023-05-04T10:49:25.605+09:00 DEBUG 8776 --- [           main] o.apache.catalina.core.StandardContext   : Starting completed
2023-05-04T10:49:25.606+09:00 DEBUG 8776 --- [           main] org.apache.catalina.mapper.Mapper        : Registered host [localhost]
2023-05-04T10:49:25.606+09:00 DEBUG 8776 --- [           main] o.apache.catalina.mapper.MapperListener  : Register Wrapper [dispatcherServlet] in Context [] for service [StandardService[Tomcat]]
2023-05-04T10:49:25.606+09:00 DEBUG 8776 --- [           main] o.apache.catalina.mapper.MapperListener  : Register Context [] for service [StandardService[Tomcat]]
2023-05-04T10:49:25.607+09:00 DEBUG 8776 --- [           main] o.apache.catalina.mapper.MapperListener  : Register host [localhost] at domain [null] for service [StandardService[Tomcat]]
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Pre-instantiating singletons in org.springframework.beans.factory.support.DefaultListableBeanFactory@418c5a9c: defining beans [org.springframework.context.annotation.internalConfigurationAnnotationProcessor,org.springframework.context.annotation.internalAutowiredAnnotationProcessor,org.springframework.context.annotation.internalCommonAnnotationProcessor,org.springframework.context.event.internalEventListenerProcessor,org.springframework.context.event.internalEventListenerFactory,demoApplication,org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory,org.springframework.boot.autoconfigure.AutoConfigurationPackages,org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration,propertySourcesPlaceholderConfigurer,org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration,websocketServletWebServerCustomizer,org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration,org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat,tomcatServletWebServerFactory,org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration,servletWebServerFactoryCustomizer,tomcatServletWebServerFactoryCustomizer,org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor,org.springframework.boot.context.internalConfigurationPropertiesBinder,org.springframework.boot.context.properties.BoundConfigurationProperties,org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter,server-org.springframework.boot.autoconfigure.web.ServerProperties,webServerFactoryCustomizerBeanPostProcessor,errorPageRegistrarBeanPostProcessor,org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration,dispatcherServlet,spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties,org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration,dispatcherServletRegistration,org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration,org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration,taskExecutorBuilder,applicationTaskExecutor,spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties,org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration,error,beanNameViewResolver,org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration,conventionErrorViewResolver,spring.web-org.springframework.boot.autoconfigure.web.WebProperties,org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration,errorAttributes,basicErrorController,errorPageCustomizer,preserveErrorControllerTargetClassPostProcessor,org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration,requestMappingHandlerAdapter,welcomePageHandlerMapping,localeResolver,themeResolver,flashMapManager,mvcConversionService,mvcValidator,mvcContentNegotiationManager,requestMappingHandlerMapping,mvcPatternParser,mvcUrlPathHelper,mvcPathMatcher,viewControllerHandlerMapping,beanNameHandlerMapping,routerFunctionMapping,resourceHandlerMapping,mvcResourceUrlProvider,defaultServletHandlerMapping,handlerFunctionAdapter,mvcUriComponentsContributor,httpRequestHandlerAdapter,simpleControllerHandlerAdapter,handlerExceptionResolver,mvcViewResolver,mvcHandlerMappingIntrospector,viewNameTranslator,org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter,defaultViewResolver,viewResolver,requestContextFilter,org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration,formContentFilter,org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration,forceAutoProxyCreatorToUseClassProxying,org.springframework.boot.autoconfigure.aop.AopAutoConfiguration,org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration,applicationAvailability,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration,standardJacksonObjectMapperBuilderCustomizer,spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration,jacksonObjectMapperBuilder,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration,parameterNamesModule,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration,jacksonObjectMapper,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration,jsonMixinModuleEntries,jsonMixinModule,org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration,jsonComponentModule,org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration,org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration,lifecycleProcessor,spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties,org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration,stringHttpMessageConverter,org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration,mappingJackson2HttpMessageConverter,org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration,org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration,messageConverters,org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration,spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties,org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration,spring.sql.init-org.springframework.boot.autoconfigure.sql.init.SqlInitializationProperties,org.springframework.boot.sql.init.dependency.DatabaseInitializationDependencyConfigurer$DependsOnDatabaseInitializationPostProcessor,org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration,taskSchedulerBuilder,spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties,org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration,restTemplateBuilderConfigurer,restTemplateBuilder,org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration,tomcatWebServerFactoryCustomizer,org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration,org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration,characterEncodingFilter,localeCharsetMappingsCustomizer,org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration,multipartConfigElement,multipartResolver,spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties,org.springframework.aop.config.internalAutoProxyCreator]; root of factory hierarchy
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.context.annotation.internalConfigurationAnnotationProcessor'
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.context.annotation.internalAutowiredAnnotationProcessor'
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.context.annotation.internalCommonAnnotationProcessor'
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.context.event.internalEventListenerProcessor'
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.context.event.internalEventListenerFactory'
2023-05-04T10:49:25.609+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'demoApplication'
2023-05-04T10:49:25.609+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'demoApplication'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'demoApplication'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.610+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.AutoConfigurationPackages'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.AutoConfigurationPackages'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.AutoConfigurationPackages'
2023-05-04T10:49:25.610+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'propertySourcesPlaceholderConfigurer'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'websocketServletWebServerCustomizer'
2023-05-04T10:49:25.610+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration'
2023-05-04T10:49:25.610+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'tomcatServletWebServerFactory'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'servletWebServerFactoryCustomizer'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'tomcatServletWebServerFactoryCustomizer'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.ConfigurationPropertiesBindingPostProcessor'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.internalConfigurationPropertiesBinder'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.611+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter'
2023-05-04T10:49:25.611+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Ignoring factory method [public static org.springframework.boot.validation.beanvalidation.MethodValidationExcludeFilter org.springframework.boot.validation.beanvalidation.MethodValidationExcludeFilter.byAnnotation(java.lang.Class,org.springframework.core.annotation.MergedAnnotations$SearchStrategy)] of bean 'org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter': org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter': Unsatisfied dependency expressed through method 'byAnnotation' parameter 1: Ambiguous argument values for parameter of type [org.springframework.core.annotation.MergedAnnotations$SearchStrategy] - did you specify the correct bean references as arguments?
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.context.properties.EnableConfigurationPropertiesRegistrar.methodValidationExcludeFilter'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'server-org.springframework.boot.autoconfigure.web.ServerProperties'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'webServerFactoryCustomizerBeanPostProcessor'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'errorPageRegistrarBeanPostProcessor'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'dispatcherServlet'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'dispatcherServletRegistration'
2023-05-04T10:49:25.612+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration'
2023-05-04T10:49:25.612+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.612+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'taskExecutorBuilder'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'taskExecutorBuilder'
2023-05-04T10:49:25.612+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.613+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties'
2023-05-04T10:49:25.613+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties'
2023-05-04T10:49:25.613+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.614+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties'
2023-05-04T10:49:25.614+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'taskExecutorBuilder' via factory method to bean named 'spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'taskExecutorBuilder'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.task.execution-org.springframework.boot.autoconfigure.task.TaskExecutionProperties'
2023-05-04T10:49:25.615+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.615+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'error'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'error'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'error'
2023-05-04T10:49:25.615+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'beanNameViewResolver'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'beanNameViewResolver'
2023-05-04T10:49:25.615+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration'
2023-05-04T10:49:25.616+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'beanNameViewResolver'
2023-05-04T10:49:25.616+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration'
2023-05-04T10:49:25.616+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration'
2023-05-04T10:49:25.616+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.616+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.618+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.618+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.618+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration' via constructor to bean named 'org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39'
2023-05-04T10:49:25.618+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration' via constructor to bean named 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.618+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration'
2023-05-04T10:49:25.618+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'conventionErrorViewResolver'
2023-05-04T10:49:25.618+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'conventionErrorViewResolver'
2023-05-04T10:49:25.618+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration'
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.template.TemplateAvailabilityProvider] names: [org.springframework.boot.autoconfigure.freemarker.FreeMarkerTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.mustache.MustacheTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.thymeleaf.ThymeleafTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.web.servlet.JspTemplateAvailabilityProvider]
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'conventionErrorViewResolver'
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.619+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'errorAttributes'
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'errorAttributes'
2023-05-04T10:49:25.619+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.620+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'errorAttributes'
2023-05-04T10:49:25.621+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'basicErrorController'
2023-05-04T10:49:25.621+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'basicErrorController'
2023-05-04T10:49:25.621+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration'
2023-05-04T10:49:25.621+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'errorAttributes'
2023-05-04T10:49:25.621+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'basicErrorController' via factory method to bean named 'errorAttributes'
2023-05-04T10:49:25.621+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'conventionErrorViewResolver'
2023-05-04T10:49:25.621+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'conventionErrorViewResolver'
2023-05-04T10:49:25.623+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'basicErrorController'
2023-05-04T10:49:25.623+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'errorPageCustomizer'
2023-05-04T10:49:25.623+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'preserveErrorControllerTargetClassPostProcessor'
2023-05-04T10:49:25.623+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.623+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.624+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.624+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.624+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration' via constructor to bean named 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.624+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration' via constructor to bean named 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.624+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration' via constructor to bean named 'org.springframework.beans.factory.support.DefaultListableBeanFactory@418c5a9c'
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Getting BeanInfo for class [org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Caching PropertyDescriptors for class [org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'applicationContext' of type [org.springframework.context.ApplicationContext]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'class' of type [java.lang.Class]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'configurers' of type [java.util.List]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'resourceLoader' of type [org.springframework.core.io.ResourceLoader]
2023-05-04T10:49:25.626+09:00 TRACE 8776 --- [           main] o.s.beans.CachedIntrospectionResults     : Found bean property 'servletContext' of type [jakarta.servlet.ServletContext]
2023-05-04T10:49:25.627+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.628+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.628+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.628+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.628+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter' via constructor to bean named 'spring.web-org.springframework.boot.autoconfigure.web.WebProperties'
2023-05-04T10:49:25.628+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter' via constructor to bean named 'spring.mvc-org.springframework.boot.autoconfigure.web.servlet.WebMvcProperties'
2023-05-04T10:49:25.628+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter' via constructor to bean named 'org.springframework.beans.factory.support.DefaultListableBeanFactory@418c5a9c'
2023-05-04T10:49:25.628+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.629+09:00 TRACE 8776 --- [           main] f.a.AutowiredAnnotationBeanPostProcessor : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration' to bean named 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.629+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.629+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.629+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.629+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.630+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.630+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.630+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.633+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.633+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.633+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcConversionService'
2023-05-04T10:49:25.633+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.635+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcConversionService'
2023-05-04T10:49:25.635+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcValidator'
2023-05-04T10:49:25.635+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcValidator'
2023-05-04T10:49:25.635+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.636+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcValidator'
2023-05-04T10:49:25.636+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerAdapter' via factory method to bean named 'mvcContentNegotiationManager'
2023-05-04T10:49:25.636+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerAdapter' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.636+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerAdapter' via factory method to bean named 'mvcValidator'
2023-05-04T10:49:25.640+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'messageConverters'
2023-05-04T10:49:25.640+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'messageConverters'
2023-05-04T10:49:25.640+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration'
2023-05-04T10:49:25.640+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration'
2023-05-04T10:49:25.641+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration'
2023-05-04T10:49:25.643+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'stringHttpMessageConverter'
2023-05-04T10:49:25.643+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'stringHttpMessageConverter'
2023-05-04T10:49:25.643+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration'
2023-05-04T10:49:25.644+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration'
2023-05-04T10:49:25.644+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration'
2023-05-04T10:49:25.644+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'environment'
2023-05-04T10:49:25.644+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'stringHttpMessageConverter' via factory method to bean named 'environment'
2023-05-04T10:49:25.647+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'stringHttpMessageConverter'
2023-05-04T10:49:25.647+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mappingJackson2HttpMessageConverter'
2023-05-04T10:49:25.647+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mappingJackson2HttpMessageConverter'
2023-05-04T10:49:25.647+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration'
2023-05-04T10:49:25.647+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration'
2023-05-04T10:49:25.648+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'jacksonObjectMapper'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'jacksonObjectMapper'
2023-05-04T10:49:25.648+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'jacksonObjectMapperBuilder'
2023-05-04T10:49:25.648+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration'
2023-05-04T10:49:25.648+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration'
2023-05-04T10:49:25.649+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration'
2023-05-04T10:49:25.649+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'standardJacksonObjectMapperBuilderCustomizer'
2023-05-04T10:49:25.649+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'standardJacksonObjectMapperBuilderCustomizer'
2023-05-04T10:49:25.649+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration'
2023-05-04T10:49:25.649+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration'
2023-05-04T10:49:25.649+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration'
2023-05-04T10:49:25.650+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties'
2023-05-04T10:49:25.650+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties'
2023-05-04T10:49:25.650+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.652+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties'
2023-05-04T10:49:25.652+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'standardJacksonObjectMapperBuilderCustomizer' via factory method to bean named 'spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties'
2023-05-04T10:49:25.653+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'parameterNamesModule'
2023-05-04T10:49:25.653+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'parameterNamesModule'
2023-05-04T10:49:25.653+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration'
2023-05-04T10:49:25.653+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration'
2023-05-04T10:49:25.653+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'parameterNamesModule'
2023-05-04T10:49:25.655+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'jsonMixinModule'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'jsonMixinModule'
2023-05-04T10:49:25.655+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration'
2023-05-04T10:49:25.655+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'jsonMixinModuleEntries'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'jsonMixinModuleEntries'
2023-05-04T10:49:25.655+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jsonMixinModuleEntries' via factory method to bean named 'org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39'
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.AutoConfigurationPackages'
2023-05-04T10:49:25.655+09:00 DEBUG 8776 --- [           main] o.s.b.a.AutoConfigurationPackages        : @EnableAutoConfiguration was declared on a class in the package 'com.example.demo'. Automatic @Repository and @Entity scanning is enabled.
2023-05-04T10:49:25.655+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.AutoConfigurationPackages'
2023-05-04T10:49:25.656+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved module-path location pattern [com/example/demo/**/*.class] to resources []
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved module-path location pattern [com/example/demo/] to resources []
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved classpath location [com/example/demo/] to resources [file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo]]
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Searching directory [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo] for files matching pattern [**/*.class]
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] .i.s.PathMatchingResourcePatternResolver : Resolved location pattern [classpath*:com/example/demo/**/*.class] to resources [file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]]
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] nModuleEntries$JsonMixinComponentScanner : Scanning file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]
2023-05-04T10:49:25.657+09:00 TRACE 8776 --- [           main] nModuleEntries$JsonMixinComponentScanner : Ignored because not matching any filter: file [/Users/iolo/workspace/iolo/modern-spring-expedition/spring-initializr-demo/demo_boot3.0.6_gradle_groovy_java17_jar__web/build/classes/java/main/com/example/demo/DemoApplication.class]
2023-05-04T10:49:25.658+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'jsonMixinModuleEntries'
2023-05-04T10:49:25.658+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jsonMixinModule' via factory method to bean named 'org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39'
2023-05-04T10:49:25.658+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jsonMixinModule' via factory method to bean named 'jsonMixinModuleEntries'
2023-05-04T10:49:25.658+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'jsonMixinModule'
2023-05-04T10:49:25.658+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'jsonComponentModule'
2023-05-04T10:49:25.658+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'jsonComponentModule'
2023-05-04T10:49:25.658+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration'
2023-05-04T10:49:25.658+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration'
2023-05-04T10:49:25.658+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration'
2023-05-04T10:49:25.659+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'jsonComponentModule'
2023-05-04T10:49:25.662+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'jsonComponentModule'
2023-05-04T10:49:25.662+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'standardJacksonObjectMapperBuilderCustomizer'
2023-05-04T10:49:25.662+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jacksonObjectMapperBuilder' via factory method to bean named 'org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39'
2023-05-04T10:49:25.662+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jacksonObjectMapperBuilder' via factory method to bean named 'standardJacksonObjectMapperBuilderCustomizer'
2023-05-04T10:49:25.664+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'jacksonObjectMapperBuilder'
2023-05-04T10:49:25.664+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'jacksonObjectMapper' via factory method to bean named 'jacksonObjectMapperBuilder'
2023-05-04T10:49:25.671+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'jacksonObjectMapper'
2023-05-04T10:49:25.671+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'mappingJackson2HttpMessageConverter' via factory method to bean named 'jacksonObjectMapper'
2023-05-04T10:49:25.672+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mappingJackson2HttpMessageConverter'
2023-05-04T10:49:25.672+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'stringHttpMessageConverter'
2023-05-04T10:49:25.672+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mappingJackson2HttpMessageConverter'
2023-05-04T10:49:25.673+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'messageConverters'
2023-05-04T10:49:25.674+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'applicationTaskExecutor'
2023-05-04T10:49:25.674+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'applicationTaskExecutor'
2023-05-04T10:49:25.674+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration'
2023-05-04T10:49:25.675+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'taskExecutorBuilder'
2023-05-04T10:49:25.675+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'applicationTaskExecutor' via factory method to bean named 'taskExecutorBuilder'
2023-05-04T10:49:25.677+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'applicationTaskExecutor'
2023-05-04T10:49:25.677+09:00 DEBUG 8776 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2023-05-04T10:49:25.678+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'applicationTaskExecutor'
2023-05-04T10:49:25.680+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.683+09:00 DEBUG 8776 --- [           main] s.w.s.m.m.a.RequestMappingHandlerAdapter : ControllerAdvice beans: 0 @ModelAttribute, 0 @InitBinder, 1 RequestBodyAdvice, 1 ResponseBodyAdvice
2023-05-04T10:49:25.699+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.699+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'welcomePageHandlerMapping'
2023-05-04T10:49:25.699+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'welcomePageHandlerMapping'
2023-05-04T10:49:25.700+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.700+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.700+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.700+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.700+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.701+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.701+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'welcomePageHandlerMapping' via factory method to bean named 'org.springframework.boot.web.servlet.context.AnnotationConfigServletWebServerApplicationContext@25641d39'
2023-05-04T10:49:25.701+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'welcomePageHandlerMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.701+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'welcomePageHandlerMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.701+09:00 TRACE 8776 --- [           main] o.s.c.io.support.SpringFactoriesLoader   : Loaded [org.springframework.boot.autoconfigure.template.TemplateAvailabilityProvider] names: [org.springframework.boot.autoconfigure.freemarker.FreeMarkerTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.mustache.MustacheTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.groovy.template.GroovyTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.thymeleaf.ThymeleafTemplateAvailabilityProvider, org.springframework.boot.autoconfigure.web.servlet.JspTemplateAvailabilityProvider]
2023-05-04T10:49:25.707+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'welcomePageHandlerMapping'
2023-05-04T10:49:25.707+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'localeResolver'
2023-05-04T10:49:25.707+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'localeResolver'
2023-05-04T10:49:25.707+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'localeResolver'
2023-05-04T10:49:25.708+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'themeResolver'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'themeResolver'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'themeResolver'
2023-05-04T10:49:25.708+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'flashMapManager'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'flashMapManager'
2023-05-04T10:49:25.708+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'flashMapManager'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcValidator'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.710+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'requestMappingHandlerMapping'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'requestMappingHandlerMapping'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.710+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.710+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerMapping' via factory method to bean named 'mvcContentNegotiationManager'
2023-05-04T10:49:25.710+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.710+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'requestMappingHandlerMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.716+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'requestMappingHandlerMapping'
2023-05-04T10:49:25.727+09:00 TRACE 8776 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping :
        c.e.d.DemoApplication:
        { [/]}: greetings(String)
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path:/error' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'configurationProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'servletConfigInitParams'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'servletContextInitParams'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'systemProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'systemEnvironment'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'random'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Could not find key 'error.path:/error' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path:/error' in PropertySource 'localProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'error.path:/error' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path' in PropertySource 'localProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'error.path' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.util.PropertyPlaceholderHelper       : Resolved placeholder 'error.path:/error'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path:/error' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'configurationProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'servletConfigInitParams'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'servletContextInitParams'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'systemProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'systemEnvironment'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'random'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Could not find key 'server.error.path:/error' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path:/error' in PropertySource 'localProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'server.error.path:/error' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path' in PropertySource 'localProperties'
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'server.error.path' in any property source
2023-05-04T10:49:25.728+09:00 TRACE 8776 --- [           main] o.s.util.PropertyPlaceholderHelper       : Resolved placeholder 'server.error.path:/error'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path:/error' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'configurationProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'servletConfigInitParams'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'servletContextInitParams'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'systemProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'systemEnvironment'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'error.path:/error' in PropertySource 'random'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Could not find key 'error.path:/error' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path:/error' in PropertySource 'localProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'error.path:/error' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'error.path' in PropertySource 'localProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'error.path' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.util.PropertyPlaceholderHelper       : Resolved placeholder 'error.path:/error'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path:/error' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'configurationProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'servletConfigInitParams'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'servletContextInitParams'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'systemProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'systemEnvironment'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Searching for key 'server.error.path:/error' in PropertySource 'random'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] ySourcesPropertyResolver$DefaultResolver : Could not find key 'server.error.path:/error' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path:/error' in PropertySource 'localProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'server.error.path:/error' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path' in PropertySource 'environmentProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Searching for key 'server.error.path' in PropertySource 'localProperties'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.c.e.PropertySourcesPropertyResolver  : Could not find key 'server.error.path' in any property source
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] o.s.util.PropertyPlaceholderHelper       : Resolved placeholder 'server.error.path:/error'
2023-05-04T10:49:25.729+09:00 TRACE 8776 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping :
        o.s.b.a.w.s.e.BasicErrorController:
        { [/error]}: error(HttpServletRequest)
        { [/error], produces [text/html]}: errorHtml(HttpServletRequest,HttpServletResponse)
2023-05-04T10:49:25.731+09:00 DEBUG 8776 --- [           main] s.w.s.m.m.a.RequestMappingHandlerMapping : 3 mappings in 'requestMappingHandlerMapping'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'requestMappingHandlerMapping'
2023-05-04T10:49:25.731+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcPatternParser'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcPatternParser'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcPatternParser'
2023-05-04T10:49:25.731+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcUrlPathHelper'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcUrlPathHelper'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcUrlPathHelper'
2023-05-04T10:49:25.731+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcPathMatcher'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcPathMatcher'
2023-05-04T10:49:25.731+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcPathMatcher'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'viewControllerHandlerMapping'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'viewControllerHandlerMapping'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'viewControllerHandlerMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'viewControllerHandlerMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'viewControllerHandlerMapping'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'beanNameHandlerMapping'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'beanNameHandlerMapping'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.732+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'beanNameHandlerMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.732+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'beanNameHandlerMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.733+09:00 DEBUG 8776 --- [           main] _.s.web.servlet.HandlerMapping.Mappings  : 'beanNameHandlerMapping' {}
2023-05-04T10:49:25.733+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'beanNameHandlerMapping'
2023-05-04T10:49:25.733+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'routerFunctionMapping'
2023-05-04T10:49:25.733+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'routerFunctionMapping'
2023-05-04T10:49:25.733+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.733+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.734+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.734+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'routerFunctionMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.734+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'routerFunctionMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.734+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'routerFunctionMapping'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'routerFunctionMapping'
2023-05-04T10:49:25.735+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'resourceHandlerMapping'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'resourceHandlerMapping'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.735+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.735+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'resourceHandlerMapping' via factory method to bean named 'mvcContentNegotiationManager'
2023-05-04T10:49:25.735+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'resourceHandlerMapping' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.735+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'resourceHandlerMapping' via factory method to bean named 'mvcResourceUrlProvider'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped [/webjars/**] onto ResourceHttpRequestHandler [classpath [META-INF/resources/webjars/]]
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped [/**] onto ResourceHttpRequestHandler [classpath [META-INF/resources/], classpath [resources/], classpath [static/], classpath [public/], ServletContext [/]]
2023-05-04T10:49:25.740+09:00 DEBUG 8776 --- [           main] _.s.web.servlet.HandlerMapping.Mappings  : 'resourceHandlerMapping' {/webjars/**=ResourceHttpRequestHandler [classpath [META-INF/resources/webjars/]], /**=ResourceHttpRequestHandler [classpath [META-INF/resources/], classpath [resources/], classpath [static/], classpath [public/], ServletContext [/]]}
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'resourceHandlerMapping'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.740+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'defaultServletHandlerMapping'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'defaultServletHandlerMapping'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'defaultServletHandlerMapping'
2023-05-04T10:49:25.740+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'handlerFunctionAdapter'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'handlerFunctionAdapter'
2023-05-04T10:49:25.740+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.741+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'handlerFunctionAdapter'
2023-05-04T10:49:25.741+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcUriComponentsContributor'
2023-05-04T10:49:25.741+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcUriComponentsContributor'
2023-05-04T10:49:25.741+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.741+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcConversionService'
2023-05-04T10:49:25.741+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.741+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'mvcUriComponentsContributor' via factory method to bean named 'mvcConversionService'
2023-05-04T10:49:25.741+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'mvcUriComponentsContributor' via factory method to bean named 'requestMappingHandlerAdapter'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcUriComponentsContributor'
2023-05-04T10:49:25.742+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'httpRequestHandlerAdapter'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'httpRequestHandlerAdapter'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'httpRequestHandlerAdapter'
2023-05-04T10:49:25.742+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'simpleControllerHandlerAdapter'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'simpleControllerHandlerAdapter'
2023-05-04T10:49:25.742+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.743+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'simpleControllerHandlerAdapter'
2023-05-04T10:49:25.743+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'handlerExceptionResolver'
2023-05-04T10:49:25.743+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'handlerExceptionResolver'
2023-05-04T10:49:25.743+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.743+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.743+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'handlerExceptionResolver' via factory method to bean named 'mvcContentNegotiationManager'
2023-05-04T10:49:25.744+09:00 DEBUG 8776 --- [           main] .m.m.a.ExceptionHandlerExceptionResolver : ControllerAdvice beans: 0 @ExceptionHandler, 1 ResponseBodyAdvice
2023-05-04T10:49:25.745+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'handlerExceptionResolver'
2023-05-04T10:49:25.745+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'mvcViewResolver'
2023-05-04T10:49:25.745+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'mvcViewResolver'
2023-05-04T10:49:25.745+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.745+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.745+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'mvcViewResolver' via factory method to bean named 'mvcContentNegotiationManager'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'mvcViewResolver'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'mvcViewResolver'
2023-05-04T10:49:25.746+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'viewNameTranslator'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'viewNameTranslator'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'viewNameTranslator'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.746+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'defaultViewResolver'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'defaultViewResolver'
2023-05-04T10:49:25.746+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.749+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'defaultViewResolver'
2023-05-04T10:49:25.749+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'viewResolver'
2023-05-04T10:49:25.749+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'viewResolver'
2023-05-04T10:49:25.749+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter'
2023-05-04T10:49:25.749+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'viewResolver' via factory method to bean named 'org.springframework.beans.factory.support.DefaultListableBeanFactory@418c5a9c'
2023-05-04T10:49:25.749+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcContentNegotiationManager'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'beanNameViewResolver'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcViewResolver'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'defaultViewResolver'
2023-05-04T10:49:25.750+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'viewResolver'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Ignoring match to currently created bean 'viewResolver': Error creating bean with name 'viewResolver': Requested bean is currently in creation: Is there an unresolvable circular reference?
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Invoking afterPropertiesSet() on bean with name 'viewResolver'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'viewResolver'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'requestContextFilter'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'formContentFilter'
2023-05-04T10:49:25.750+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'forceAutoProxyCreatorToUseClassProxying'
2023-05-04T10:49:25.750+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration'
2023-05-04T10:49:25.750+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.aop.AopAutoConfiguration'
2023-05-04T10:49:25.751+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration'
2023-05-04T10:49:25.751+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'applicationAvailability'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'applicationAvailability'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'applicationAvailability'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'standardJacksonObjectMapperBuilderCustomizer'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.jackson-org.springframework.boot.autoconfigure.jackson.JacksonProperties'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'parameterNamesModule'
2023-05-04T10:49:25.751+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'jacksonObjectMapper'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'jsonMixinModuleEntries'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'jsonMixinModule'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'jsonComponentModule'
2023-05-04T10:49:25.752+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration'
2023-05-04T10:49:25.752+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration'
2023-05-04T10:49:25.752+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'lifecycleProcessor'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'lifecycleProcessor'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration'
2023-05-04T10:49:25.752+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties'
2023-05-04T10:49:25.752+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties'
2023-05-04T10:49:25.753+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'lifecycleProcessor' via factory method to bean named 'spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'lifecycleProcessor'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.lifecycle-org.springframework.boot.autoconfigure.context.LifecycleProperties'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'stringHttpMessageConverter'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mappingJackson2HttpMessageConverter'
2023-05-04T10:49:25.753+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'messageConverters'
2023-05-04T10:49:25.753+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration'
2023-05-04T10:49:25.753+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration'
2023-05-04T10:49:25.754+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties'
2023-05-04T10:49:25.754+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties'
2023-05-04T10:49:25.755+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration' via constructor to bean named 'spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.info-org.springframework.boot.autoconfigure.info.ProjectInfoProperties'
2023-05-04T10:49:25.755+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration'
2023-05-04T10:49:25.755+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.sql.init-org.springframework.boot.autoconfigure.sql.init.SqlInitializationProperties'
2023-05-04T10:49:25.755+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.sql.init-org.springframework.boot.autoconfigure.sql.init.SqlInitializationProperties'
2023-05-04T10:49:25.756+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.756+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.sql.init-org.springframework.boot.autoconfigure.sql.init.SqlInitializationProperties'
2023-05-04T10:49:25.756+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.sql.init.dependency.DatabaseInitializationDependencyConfigurer$DependsOnDatabaseInitializationPostProcessor'
2023-05-04T10:49:25.756+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration'
2023-05-04T10:49:25.756+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration'
2023-05-04T10:49:25.757+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration'
2023-05-04T10:49:25.757+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'taskSchedulerBuilder'
2023-05-04T10:49:25.757+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'taskSchedulerBuilder'
2023-05-04T10:49:25.757+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration'
2023-05-04T10:49:25.757+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties'
2023-05-04T10:49:25.757+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties'
2023-05-04T10:49:25.757+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.context.properties.BoundConfigurationProperties'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties'
2023-05-04T10:49:25.758+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Autowiring by type from bean name 'taskSchedulerBuilder' via factory method to bean named 'spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'taskSchedulerBuilder'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.task.scheduling-org.springframework.boot.autoconfigure.task.TaskSchedulingProperties'
2023-05-04T10:49:25.758+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'tomcatWebServerFactoryCustomizer'
2023-05-04T10:49:25.758+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration'
2023-05-04T10:49:25.758+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'characterEncodingFilter'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'localeCharsetMappingsCustomizer'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'multipartConfigElement'
2023-05-04T10:49:25.759+09:00 DEBUG 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating shared instance of singleton bean 'multipartResolver'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Creating instance of bean 'multipartResolver'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Finished creating instance of bean 'multipartResolver'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'spring.servlet.multipart-org.springframework.boot.autoconfigure.web.servlet.MultipartProperties'
2023-05-04T10:49:25.759+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.aop.config.internalAutoProxyCreator'
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: com.example.demo.DemoApplication$$SpringCGLIB$$0
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration$TomcatWebSocketConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.websocket.servlet.WebSocketServletAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryConfiguration$EmbeddedTomcat
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.ServletWebServerFactoryAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration$DispatcherServletRegistrationConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.DispatcherServletAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.task.TaskExecutionAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$WhitelabelErrorViewConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration$DefaultErrorViewResolverConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.error.ErrorMvcAutoConfiguration
2023-05-04T10:49:25.760+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$WebMvcAutoConfigurationAdapter
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.aop.AopAutoConfiguration$ClassProxyingConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.aop.AopAutoConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$Jackson2ObjectMapperBuilderCustomizerConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperBuilderConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$ParameterNamesModuleConfiguration
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: com.fasterxml.jackson.module.paramnames.ParameterNamesModule
2023-05-04T10:49:25.761+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonObjectMapperConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: com.fasterxml.jackson.databind.ObjectMapper
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration$JacksonMixinConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.jackson.JacksonAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration$StringHttpMessageConverterConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration$MappingJackson2HttpMessageConverterConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.http.JacksonHttpMessageConvertersConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.http.HttpMessageConvertersAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.sql.init.SqlInitializationAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.task.TaskSchedulingAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.client.RestTemplateAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration$TomcatWebServerFactoryCustomizerConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.embedded.EmbeddedWebServerFactoryCustomizerAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.HttpEncodingAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.springframework.boot.autoconfigure.web.servlet.MultipartAutoConfiguration
2023-05-04T10:49:25.762+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: jakarta.servlet.MultipartConfigElement
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.c.e.EventListenerMethodProcessor     : No @EventListener annotations found on bean class: org.apache.catalina.core.ApplicationContextFacade
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'lifecycleProcessor'
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] ConfigServletWebServerApplicationContext : Using LifecycleProcessor [org.springframework.context.support.DefaultLifecycleProcessor@124ac145]
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'lifecycleProcessor'
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'springBootLoggingLifecycle'
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'webServerGracefulShutdown'
2023-05-04T10:49:25.763+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'webServerStartStop'
2023-05-04T10:49:25.765+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting beans in phase -2147483647
2023-05-04T10:49:25.765+09:00 TRACE 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting bean 'springBootLoggingLifecycle' of type [org.springframework.boot.context.logging.LoggingApplicationListener$Lifecycle]
2023-05-04T10:49:25.765+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Successfully started bean 'springBootLoggingLifecycle'
2023-05-04T10:49:25.765+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting beans in phase 2147481599
2023-05-04T10:49:25.765+09:00 TRACE 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting bean 'webServerStartStop' of type [org.springframework.boot.web.servlet.context.WebServerStartStopLifecycle]
2023-05-04T10:49:25.778+09:00 DEBUG 8776 --- [o-8080-Acceptor] o.apache.tomcat.util.threads.LimitLatch  : Counting up[http-nio-8080-Acceptor] latch=0
2023-05-04T10:49:25.778+09:00  INFO 8776 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2023-05-04T10:49:25.779+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Successfully started bean 'webServerStartStop'
2023-05-04T10:49:25.779+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting beans in phase 2147482623
2023-05-04T10:49:25.779+09:00 TRACE 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Starting bean 'webServerGracefulShutdown' of type [org.springframework.boot.web.context.WebServerGracefulShutdownLifecycle]
2023-05-04T10:49:25.779+09:00 DEBUG 8776 --- [           main] o.s.c.support.DefaultLifecycleProcessor  : Successfully started bean 'webServerGracefulShutdown'
2023-05-04T10:49:25.779+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'org.springframework.boot.autoconfigure.internalCachingMetadataReaderFactory'
2023-05-04T10:49:25.779+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'mvcResourceUrlProvider'
2023-05-04T10:49:25.786+09:00 DEBUG 8776 --- [           main] .s.b.a.l.ConditionEvaluationReportLogger :


============================
CONDITIONS EVALUATION REPORT
============================


Positive matches:
-----------------

   AopAutoConfiguration matched:
      - @ConditionalOnProperty (spring.aop.auto=true) matched (OnPropertyCondition)

   AopAutoConfiguration.ClassProxyingConfiguration matched:
      - @ConditionalOnMissingClass did not find unwanted class 'org.aspectj.weaver.Advice' (OnClassCondition)
      - @ConditionalOnProperty (spring.aop.proxy-target-class=true) matched (OnPropertyCondition)

   ApplicationAvailabilityAutoConfiguration#applicationAvailability matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.availability.ApplicationAvailability; SearchStrategy: all) did not find any beans (OnBeanCondition)

   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)

   DispatcherServletAutoConfiguration.DispatcherServletConfiguration matched:
      - @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration' (OnClassCondition)
      - Default DispatcherServlet did not find dispatcher servlet beans (DispatcherServletAutoConfiguration.DefaultDispatcherServletCondition)

   DispatcherServletAutoConfiguration.DispatcherServletRegistrationConfiguration matched:
      - @ConditionalOnClass found required class 'jakarta.servlet.ServletRegistration' (OnClassCondition)
      - DispatcherServlet Registration did not find servlet registration bean (DispatcherServletAutoConfiguration.DispatcherServletRegistrationCondition)

   DispatcherServletAutoConfiguration.DispatcherServletRegistrationConfiguration#dispatcherServletRegistration matched:
      - @ConditionalOnBean (names: dispatcherServlet types: org.springframework.web.servlet.DispatcherServlet; SearchStrategy: all) found bean 'dispatcherServlet' (OnBeanCondition)

   EmbeddedWebServerFactoryCustomizerAutoConfiguration matched:
      - @ConditionalOnWebApplication (required) found 'session' scope (OnWebApplicationCondition)
      - @ConditionalOnWarDeployment the application is not deployed as a WAR file. (OnWarDeploymentCondition)

   EmbeddedWebServerFactoryCustomizerAutoConfiguration.TomcatWebServerFactoryCustomizerConfiguration matched:
      - @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol' (OnClassCondition)

   ErrorMvcAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)

   ErrorMvcAutoConfiguration#basicErrorController matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.error.ErrorController; SearchStrategy: current) did not find any beans (OnBeanCondition)

   ErrorMvcAutoConfiguration#errorAttributes matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.error.ErrorAttributes; SearchStrategy: current) did not find any beans (OnBeanCondition)

   ErrorMvcAutoConfiguration.DefaultErrorViewResolverConfiguration#conventionErrorViewResolver matched:
      - @ConditionalOnBean (types: org.springframework.web.servlet.DispatcherServlet; SearchStrategy: all) found bean 'dispatcherServlet'; @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.web.servlet.error.ErrorViewResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   ErrorMvcAutoConfiguration.WhitelabelErrorViewConfiguration matched:
      - @ConditionalOnProperty (server.error.whitelabel.enabled) matched (OnPropertyCondition)
      - ErrorTemplate Missing did not find error template view (ErrorMvcAutoConfiguration.ErrorTemplateMissingCondition)

   ErrorMvcAutoConfiguration.WhitelabelErrorViewConfiguration#beanNameViewResolver matched:
      - @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.BeanNameViewResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   ErrorMvcAutoConfiguration.WhitelabelErrorViewConfiguration#defaultErrorView matched:
      - @ConditionalOnMissingBean (names: error; SearchStrategy: all) did not find any beans (OnBeanCondition)

   GenericCacheConfiguration matched:
      - Cache org.springframework.boot.autoconfigure.cache.GenericCacheConfiguration automatic cache type (CacheCondition)

   HttpEncodingAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.filter.CharacterEncodingFilter' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)
      - @ConditionalOnProperty (server.servlet.encoding.enabled) matched (OnPropertyCondition)

   HttpEncodingAutoConfiguration#characterEncodingFilter matched:
      - @ConditionalOnMissingBean (types: org.springframework.web.filter.CharacterEncodingFilter; SearchStrategy: all) did not find any beans (OnBeanCondition)

   HttpMessageConvertersAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.http.converter.HttpMessageConverter' (OnClassCondition)
      - NoneNestedConditions 0 matched 1 did not; NestedCondition on HttpMessageConvertersAutoConfiguration.NotReactiveWebApplicationCondition.ReactiveWebApplication did not find reactive web application classes (HttpMessageConvertersAutoConfiguration.NotReactiveWebApplicationCondition)

   HttpMessageConvertersAutoConfiguration#messageConverters matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.http.HttpMessageConverters; SearchStrategy: all) did not find any beans (OnBeanCondition)

   HttpMessageConvertersAutoConfiguration.StringHttpMessageConverterConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.http.converter.StringHttpMessageConverter' (OnClassCondition)

   HttpMessageConvertersAutoConfiguration.StringHttpMessageConverterConfiguration#stringHttpMessageConverter matched:
      - @ConditionalOnMissingBean (types: org.springframework.http.converter.StringHttpMessageConverter; SearchStrategy: all) did not find any beans (OnBeanCondition)

   JacksonAutoConfiguration matched:
      - @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper' (OnClassCondition)

   JacksonAutoConfiguration.Jackson2ObjectMapperBuilderCustomizerConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder' (OnClassCondition)

   JacksonAutoConfiguration.JacksonObjectMapperBuilderConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder' (OnClassCondition)

   JacksonAutoConfiguration.JacksonObjectMapperBuilderConfiguration#jacksonObjectMapperBuilder matched:
      - @ConditionalOnMissingBean (types: org.springframework.http.converter.json.Jackson2ObjectMapperBuilder; SearchStrategy: all) did not find any beans (OnBeanCondition)

   JacksonAutoConfiguration.JacksonObjectMapperConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.http.converter.json.Jackson2ObjectMapperBuilder' (OnClassCondition)

   JacksonAutoConfiguration.JacksonObjectMapperConfiguration#jacksonObjectMapper matched:
      - @ConditionalOnMissingBean (types: com.fasterxml.jackson.databind.ObjectMapper; SearchStrategy: all) did not find any beans (OnBeanCondition)

   JacksonAutoConfiguration.ParameterNamesModuleConfiguration matched:
      - @ConditionalOnClass found required class 'com.fasterxml.jackson.module.paramnames.ParameterNamesModule' (OnClassCondition)

   JacksonAutoConfiguration.ParameterNamesModuleConfiguration#parameterNamesModule matched:
      - @ConditionalOnMissingBean (types: com.fasterxml.jackson.module.paramnames.ParameterNamesModule; SearchStrategy: all) did not find any beans (OnBeanCondition)

   JacksonHttpMessageConvertersConfiguration.MappingJackson2HttpMessageConverterConfiguration matched:
      - @ConditionalOnClass found required class 'com.fasterxml.jackson.databind.ObjectMapper' (OnClassCondition)
      - @ConditionalOnProperty (spring.mvc.converters.preferred-json-mapper=jackson) matched (OnPropertyCondition)
      - @ConditionalOnBean (types: com.fasterxml.jackson.databind.ObjectMapper; SearchStrategy: all) found bean 'jacksonObjectMapper' (OnBeanCondition)

   JacksonHttpMessageConvertersConfiguration.MappingJackson2HttpMessageConverterConfiguration#mappingJackson2HttpMessageConverter matched:
      - @ConditionalOnMissingBean (types: org.springframework.http.converter.json.MappingJackson2HttpMessageConverter ignored: org.springframework.hateoas.server.mvc.TypeConstrainedMappingJackson2HttpMessageConverter,org.springframework.data.rest.webmvc.alps.AlpsJsonHttpMessageConverter; SearchStrategy: all) did not find any beans (OnBeanCondition)

   LifecycleAutoConfiguration#defaultLifecycleProcessor matched:
      - @ConditionalOnMissingBean (names: lifecycleProcessor; SearchStrategy: current) did not find any beans (OnBeanCondition)

   MultipartAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.multipart.support.StandardServletMultipartResolver', 'jakarta.servlet.MultipartConfigElement' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)
      - @ConditionalOnProperty (spring.servlet.multipart.enabled) matched (OnPropertyCondition)

   MultipartAutoConfiguration#multipartConfigElement matched:
      - @ConditionalOnMissingBean (types: jakarta.servlet.MultipartConfigElement; SearchStrategy: all) did not find any beans (OnBeanCondition)

   MultipartAutoConfiguration#multipartResolver matched:
      - @ConditionalOnMissingBean (types: org.springframework.web.multipart.MultipartResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   NoOpCacheConfiguration matched:
      - Cache org.springframework.boot.autoconfigure.cache.NoOpCacheConfiguration automatic cache type (CacheCondition)

   PropertyPlaceholderAutoConfiguration#propertySourcesPlaceholderConfigurer matched:
      - @ConditionalOnMissingBean (types: org.springframework.context.support.PropertySourcesPlaceholderConfigurer; SearchStrategy: current) did not find any beans (OnBeanCondition)

   RestTemplateAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.client.RestTemplate' (OnClassCondition)
      - NoneNestedConditions 0 matched 1 did not; NestedCondition on RestTemplateAutoConfiguration.NotReactiveWebApplicationCondition.ReactiveWebApplication did not find reactive web application classes (RestTemplateAutoConfiguration.NotReactiveWebApplicationCondition)

   RestTemplateAutoConfiguration#restTemplateBuilder matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.web.client.RestTemplateBuilder; SearchStrategy: all) did not find any beans (OnBeanCondition)

   RestTemplateAutoConfiguration#restTemplateBuilderConfigurer matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.autoconfigure.web.client.RestTemplateBuilderConfigurer; SearchStrategy: all) did not find any beans (OnBeanCondition)

   ServletWebServerFactoryAutoConfiguration matched:
      - @ConditionalOnClass found required class 'jakarta.servlet.ServletRequest' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)

   ServletWebServerFactoryAutoConfiguration#tomcatServletWebServerFactoryCustomizer matched:
      - @ConditionalOnClass found required class 'org.apache.catalina.startup.Tomcat' (OnClassCondition)

   ServletWebServerFactoryConfiguration.EmbeddedTomcat matched:
      - @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol' (OnClassCondition)
      - @ConditionalOnMissingBean (types: org.springframework.boot.web.servlet.server.ServletWebServerFactory; SearchStrategy: current) did not find any beans (OnBeanCondition)

   SimpleCacheConfiguration matched:
      - Cache org.springframework.boot.autoconfigure.cache.SimpleCacheConfiguration automatic cache type (CacheCondition)

   SqlInitializationAutoConfiguration matched:
      - @ConditionalOnProperty (spring.sql.init.enabled) matched (OnPropertyCondition)
      - NoneNestedConditions 0 matched 1 did not; NestedCondition on SqlInitializationAutoConfiguration.SqlInitializationModeCondition.ModeIsNever @ConditionalOnProperty (spring.sql.init.mode=never) did not find property 'mode' (SqlInitializationAutoConfiguration.SqlInitializationModeCondition)

   TaskExecutionAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor' (OnClassCondition)

   TaskExecutionAutoConfiguration#applicationTaskExecutor matched:
      - @ConditionalOnMissingBean (types: java.util.concurrent.Executor; SearchStrategy: all) did not find any beans (OnBeanCondition)

   TaskExecutionAutoConfiguration#taskExecutorBuilder matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.task.TaskExecutorBuilder; SearchStrategy: all) did not find any beans (OnBeanCondition)

   TaskSchedulingAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler' (OnClassCondition)

   TaskSchedulingAutoConfiguration#taskSchedulerBuilder matched:
      - @ConditionalOnMissingBean (types: org.springframework.boot.task.TaskSchedulerBuilder; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'org.springframework.web.servlet.DispatcherServlet', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)
      - @ConditionalOnMissingBean (types: org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration#formContentFilter matched:
      - @ConditionalOnProperty (spring.mvc.formcontent.filter.enabled) matched (OnPropertyCondition)
      - @ConditionalOnMissingBean (types: org.springframework.web.filter.FormContentFilter; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.EnableWebMvcConfiguration#flashMapManager matched:
      - @ConditionalOnMissingBean (names: flashMapManager; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.EnableWebMvcConfiguration#localeResolver matched:
      - @ConditionalOnMissingBean (names: localeResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.EnableWebMvcConfiguration#themeResolver matched:
      - @ConditionalOnMissingBean (names: themeResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.WebMvcAutoConfigurationAdapter#defaultViewResolver matched:
      - @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.InternalResourceViewResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.WebMvcAutoConfigurationAdapter#requestContextFilter matched:
      - @ConditionalOnMissingBean (types: org.springframework.web.context.request.RequestContextListener,org.springframework.web.filter.RequestContextFilter; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebMvcAutoConfiguration.WebMvcAutoConfigurationAdapter#viewResolver matched:
      - @ConditionalOnBean (types: org.springframework.web.servlet.ViewResolver; SearchStrategy: all) found beans 'defaultViewResolver', 'beanNameViewResolver', 'mvcViewResolver'; @ConditionalOnMissingBean (names: viewResolver types: org.springframework.web.servlet.view.ContentNegotiatingViewResolver; SearchStrategy: all) did not find any beans (OnBeanCondition)

   WebSocketServletAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'jakarta.servlet.Servlet', 'jakarta.websocket.server.ServerContainer' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)

   WebSocketServletAutoConfiguration.TomcatWebSocketConfiguration matched:
      - @ConditionalOnClass found required classes 'org.apache.catalina.startup.Tomcat', 'org.apache.tomcat.websocket.server.WsSci' (OnClassCondition)

   WebSocketServletAutoConfiguration.TomcatWebSocketConfiguration#websocketServletWebServerCustomizer matched:
      - @ConditionalOnMissingBean (names: websocketServletWebServerCustomizer; SearchStrategy: all) did not find any beans (OnBeanCondition)


Negative matches:
-----------------

   AopAutoConfiguration.AspectJAutoProxyingConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.aspectj.weaver.Advice' (OnClassCondition)

   ArtemisAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.jms.ConnectionFactory' (OnClassCondition)

   BatchAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.batch.core.launch.JobLauncher' (OnClassCondition)

   Cache2kCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.cache2k.Cache2kBuilder' (OnClassCondition)

   CacheAutoConfiguration:
      Did not match:
         - @ConditionalOnBean (types: org.springframework.cache.interceptor.CacheAspectSupport; SearchStrategy: all) did not find any beans of type org.springframework.cache.interceptor.CacheAspectSupport (OnBeanCondition)
      Matched:
         - @ConditionalOnClass found required class 'org.springframework.cache.CacheManager' (OnClassCondition)

   CacheAutoConfiguration.CacheManagerEntityManagerFactoryDependsOnPostProcessor:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean' (OnClassCondition)
         - Ancestor org.springframework.boot.autoconfigure.cache.CacheAutoConfiguration did not match (ConditionEvaluationReport.AncestorsMatchedCondition)

   CaffeineCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.github.benmanes.caffeine.cache.Caffeine' (OnClassCondition)

   CassandraAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession' (OnClassCondition)

   CassandraDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession' (OnClassCondition)

   CassandraReactiveDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession' (OnClassCondition)

   CassandraReactiveRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.cassandra.ReactiveSession' (OnClassCondition)

   CassandraRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.datastax.oss.driver.api.core.CqlSession' (OnClassCondition)

   ClientHttpConnectorAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient' (OnClassCondition)

   CodecsAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient' (OnClassCondition)

   CouchbaseAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster' (OnClassCondition)

   CouchbaseCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster' (OnClassCondition)

   CouchbaseDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Bucket' (OnClassCondition)

   CouchbaseReactiveDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster' (OnClassCondition)

   CouchbaseReactiveRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Cluster' (OnClassCondition)

   CouchbaseRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.couchbase.client.java.Bucket' (OnClassCondition)

   DataSourceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType' (OnClassCondition)

   DataSourceInitializationConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.init.DatabasePopulator' (OnClassCondition)

   DataSourceTransactionManagerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.core.JdbcTemplate' (OnClassCondition)

   DispatcherServletAutoConfiguration.DispatcherServletConfiguration#multipartResolver:
      Did not match:
         - @ConditionalOnBean (types: org.springframework.web.multipart.MultipartResolver; SearchStrategy: all) did not find any beans of type org.springframework.web.multipart.MultipartResolver (OnBeanCondition)

   ElasticsearchClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'co.elastic.clients.elasticsearch.ElasticsearchClient' (OnClassCondition)

   ElasticsearchDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.client.elc.ElasticsearchTemplate' (OnClassCondition)

   ElasticsearchRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.repository.ElasticsearchRepository' (OnClassCondition)

   ElasticsearchRestClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.elasticsearch.client.RestClientBuilder' (OnClassCondition)

   EmbeddedLdapAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.unboundid.ldap.listener.InMemoryDirectoryServer' (OnClassCondition)

   EmbeddedWebServerFactoryCustomizerAutoConfiguration.JettyWebServerFactoryCustomizerConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required classes 'org.eclipse.jetty.server.Server', 'org.eclipse.jetty.util.Loader', 'org.eclipse.jetty.webapp.WebAppContext' (OnClassCondition)

   EmbeddedWebServerFactoryCustomizerAutoConfiguration.NettyWebServerFactoryCustomizerConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'reactor.netty.http.server.HttpServer' (OnClassCondition)

   EmbeddedWebServerFactoryCustomizerAutoConfiguration.UndertowWebServerFactoryCustomizerConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required classes 'io.undertow.Undertow', 'org.xnio.SslClientAuthMode' (OnClassCondition)

   ErrorWebFluxAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer' (OnClassCondition)

   FlywayAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.flywaydb.core.Flyway' (OnClassCondition)

   FreeMarkerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'freemarker.template.Configuration' (OnClassCondition)

   GraphQlAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlQueryByExampleAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlQuerydslAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlRSocketAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlReactiveQueryByExampleAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlReactiveQuerydslAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlWebFluxAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlWebFluxSecurityAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlWebMvcAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GraphQlWebMvcSecurityAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   GroovyTemplateAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'groovy.text.markup.MarkupTemplateEngine' (OnClassCondition)

   GsonAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.google.gson.Gson' (OnClassCondition)

   GsonHttpMessageConvertersConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.google.gson.Gson' (OnClassCondition)

   H2ConsoleAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.h2.server.web.JakartaWebServlet' (OnClassCondition)

   HazelcastAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance' (OnClassCondition)

   HazelcastCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance' (OnClassCondition)

   HazelcastJpaDependencyAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.hazelcast.core.HazelcastInstance' (OnClassCondition)

   HibernateJpaAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.persistence.EntityManager' (OnClassCondition)

   HttpHandlerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.DispatcherHandler' (OnClassCondition)

   HypermediaAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.hateoas.EntityModel' (OnClassCondition)

   InfinispanCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.infinispan.spring.embedded.provider.SpringEmbeddedCacheManager' (OnClassCondition)

   InfluxDbAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.influxdb.InfluxDB' (OnClassCondition)

   IntegrationAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.integration.config.EnableIntegration' (OnClassCondition)

   JCacheCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'javax.cache.Caching' (OnClassCondition)

   JacksonHttpMessageConvertersConfiguration.MappingJackson2XmlHttpMessageConverterConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.fasterxml.jackson.dataformat.xml.XmlMapper' (OnClassCondition)

   JdbcRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.jdbc.repository.config.AbstractJdbcConfiguration' (OnClassCondition)

   JdbcTemplateAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.core.JdbcTemplate' (OnClassCondition)

   JerseyAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.glassfish.jersey.server.spring.SpringComponentProvider' (OnClassCondition)

   JmsAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.jms.Message' (OnClassCondition)

   JmxAutoConfiguration:
      Did not match:
         - @ConditionalOnProperty (spring.jmx.enabled=true) did not find property 'enabled' (OnPropertyCondition)
      Matched:
         - @ConditionalOnClass found required class 'org.springframework.jmx.export.MBeanExporter' (OnClassCondition)

   JndiConnectionFactoryAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jms.core.JmsTemplate' (OnClassCondition)

   JndiDataSourceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.jdbc.datasource.embedded.EmbeddedDatabaseType' (OnClassCondition)

   JooqAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.jooq.DSLContext' (OnClassCondition)

   JpaRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.jpa.repository.JpaRepository' (OnClassCondition)

   JsonbAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.json.bind.Jsonb' (OnClassCondition)

   JsonbHttpMessageConvertersConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.json.bind.Jsonb' (OnClassCondition)

   JtaAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.transaction.Transaction' (OnClassCondition)

   KafkaAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.kafka.core.KafkaTemplate' (OnClassCondition)

   LdapAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.ldap.core.ContextSource' (OnClassCondition)

   LdapRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.ldap.repository.LdapRepository' (OnClassCondition)

   LiquibaseAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'liquibase.change.DatabaseChange' (OnClassCondition)

   MailSenderAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.activation.MimeType' (OnClassCondition)

   MailSenderValidatorAutoConfiguration:
      Did not match:
         - @ConditionalOnSingleCandidate did not find required type 'org.springframework.mail.javamail.JavaMailSenderImpl' (OnBeanCondition)

   MessageSourceAutoConfiguration:
      Did not match:
         - ResourceBundle did not find bundle with basename messages (MessageSourceAutoConfiguration.ResourceBundleCondition)

   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient' (OnClassCondition)

   MongoDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient' (OnClassCondition)

   MongoReactiveAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient' (OnClassCondition)

   MongoReactiveDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient' (OnClassCondition)

   MongoReactiveRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.reactivestreams.client.MongoClient' (OnClassCondition)

   MongoRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient' (OnClassCondition)

   MustacheAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.samskivert.mustache.Mustache' (OnClassCondition)

   Neo4jAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver' (OnClassCondition)

   Neo4jDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver' (OnClassCondition)

   Neo4jReactiveDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver' (OnClassCondition)

   Neo4jReactiveRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver' (OnClassCondition)

   Neo4jRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.neo4j.driver.Driver' (OnClassCondition)

   NettyAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.netty.util.NettyRuntime' (OnClassCondition)

   OAuth2ClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.config.annotation.web.configuration.EnableWebSecurity' (OnClassCondition)

   OAuth2ResourceServerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.oauth2.server.resource.authentication.BearerTokenAuthenticationToken' (OnClassCondition)

   PersistenceExceptionTranslationAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor' (OnClassCondition)

   ProjectInfoAutoConfiguration#buildProperties:
      Did not match:
         - @ConditionalOnResource did not find resource '${spring.info.build.location:classpath:META-INF/build-info.properties}' (OnResourceCondition)

   ProjectInfoAutoConfiguration#gitProperties:
      Did not match:
         - GitResource did not find git info at classpath:git.properties (ProjectInfoAutoConfiguration.GitResourceAvailableCondition)

   QuartzAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.quartz.Scheduler' (OnClassCondition)

   R2dbcAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.r2dbc.spi.ConnectionFactory' (OnClassCondition)

   R2dbcDataAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.r2dbc.core.R2dbcEntityTemplate' (OnClassCondition)

   R2dbcInitializationConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required classes 'io.r2dbc.spi.ConnectionFactory', 'org.springframework.r2dbc.connection.init.DatabasePopulator' (OnClassCondition)

   R2dbcRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.r2dbc.spi.ConnectionFactory' (OnClassCondition)

   R2dbcTransactionManagerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.r2dbc.connection.R2dbcTransactionManager' (OnClassCondition)

   RSocketGraphQlClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'graphql.GraphQL' (OnClassCondition)

   RSocketMessagingAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.rsocket.RSocket' (OnClassCondition)

   RSocketRequesterAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.rsocket.RSocket' (OnClassCondition)

   RSocketSecurityAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.rsocket.core.SecuritySocketAcceptorInterceptor' (OnClassCondition)

   RSocketServerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.rsocket.core.RSocketServer' (OnClassCondition)

   RSocketStrategiesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.netty.buffer.PooledByteBufAllocator' (OnClassCondition)

   RabbitAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.rabbitmq.client.Channel' (OnClassCondition)

   ReactiveElasticsearchClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'co.elastic.clients.transport.ElasticsearchTransport' (OnClassCondition)

   ReactiveElasticsearchRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.elasticsearch.client.elc.ReactiveElasticsearchClient' (OnClassCondition)

   ReactiveMultipartAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer' (OnClassCondition)

   ReactiveOAuth2ClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux' (OnClassCondition)

   ReactiveOAuth2ResourceServerAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.config.annotation.web.reactive.EnableWebFluxSecurity' (OnClassCondition)

   ReactiveSecurityAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux' (OnClassCondition)

   ReactiveUserDetailsServiceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.authentication.ReactiveAuthenticationManager' (OnClassCondition)

   ReactiveWebServerFactoryAutoConfiguration:
      Did not match:
         - @ConditionalOnWebApplication did not find reactive web application classes (OnWebApplicationCondition)

   RedisAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.redis.core.RedisOperations' (OnClassCondition)

   RedisCacheConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.redis.connection.RedisConnectionFactory' (OnClassCondition)

   RedisReactiveAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'reactor.core.publisher.Flux' (OnClassCondition)

   RedisRepositoriesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.redis.repository.configuration.EnableRedisRepositories' (OnClassCondition)

   RepositoryRestMvcAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.rest.webmvc.config.RepositoryRestMvcConfiguration' (OnClassCondition)

   Saml2RelyingPartyAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.saml2.provider.service.registration.RelyingPartyRegistrationRepository' (OnClassCondition)

   SecurityAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.authentication.DefaultAuthenticationEventPublisher' (OnClassCondition)

   SecurityFilterAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.config.http.SessionCreationPolicy' (OnClassCondition)

   SendGridAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.sendgrid.SendGrid' (OnClassCondition)

   ServletWebServerFactoryAutoConfiguration.ForwardedHeaderFilterConfiguration:
      Did not match:
         - @ConditionalOnProperty (server.forward-headers-strategy=framework) did not find property 'server.forward-headers-strategy' (OnPropertyCondition)

   ServletWebServerFactoryConfiguration.EmbeddedJetty:
      Did not match:
         - @ConditionalOnClass did not find required classes 'org.eclipse.jetty.server.Server', 'org.eclipse.jetty.util.Loader', 'org.eclipse.jetty.webapp.WebAppContext' (OnClassCondition)

   ServletWebServerFactoryConfiguration.EmbeddedUndertow:
      Did not match:
         - @ConditionalOnClass did not find required classes 'io.undertow.Undertow', 'org.xnio.SslClientAuthMode' (OnClassCondition)

   SessionAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.session.Session' (OnClassCondition)

   SpringApplicationAdminJmxAutoConfiguration:
      Did not match:
         - @ConditionalOnProperty (spring.application.admin.enabled=true) did not find property 'enabled' (OnPropertyCondition)

   SpringDataWebAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.data.web.PageableHandlerMethodArgumentResolver' (OnClassCondition)

   TaskSchedulingAutoConfiguration#scheduledBeanLazyInitializationExcludeFilter:
      Did not match:
         - @ConditionalOnBean (names: org.springframework.context.annotation.internalScheduledAnnotationProcessor; SearchStrategy: all) did not find any beans named org.springframework.context.annotation.internalScheduledAnnotationProcessor (OnBeanCondition)

   TaskSchedulingAutoConfiguration#taskScheduler:
      Did not match:
         - @ConditionalOnBean (names: org.springframework.context.annotation.internalScheduledAnnotationProcessor; SearchStrategy: all) did not find any beans named org.springframework.context.annotation.internalScheduledAnnotationProcessor (OnBeanCondition)

   ThymeleafAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.thymeleaf.spring6.SpringTemplateEngine' (OnClassCondition)

   TransactionAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.transaction.PlatformTransactionManager' (OnClassCondition)

   UserDetailsServiceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.security.authentication.AuthenticationManager' (OnClassCondition)

   ValidationAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.validation.executable.ExecutableValidator' (OnClassCondition)

   WebClientAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.function.client.WebClient' (OnClassCondition)

   WebFluxAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.reactive.config.WebFluxConfigurer' (OnClassCondition)

   WebMvcAutoConfiguration#hiddenHttpMethodFilter:
      Did not match:
         - @ConditionalOnProperty (spring.mvc.hiddenmethod.filter.enabled) did not find property 'enabled' (OnPropertyCondition)

   WebMvcAutoConfiguration.ProblemDetailsErrorHandlingConfiguration:
      Did not match:
         - @ConditionalOnProperty (spring.mvc.problemdetails.enabled=true) did not find property 'enabled' (OnPropertyCondition)

   WebMvcAutoConfiguration.ResourceChainCustomizerConfiguration:
      Did not match:
         - @ConditionalOnEnabledResourceChain did not find class org.webjars.WebJarAssetLocator (OnEnabledResourceChainCondition)

   WebMvcAutoConfiguration.WebMvcAutoConfigurationAdapter#beanNameViewResolver:
      Did not match:
         - @ConditionalOnMissingBean (types: org.springframework.web.servlet.view.BeanNameViewResolver; SearchStrategy: all) found beans of type 'org.springframework.web.servlet.view.BeanNameViewResolver' beanNameViewResolver (OnBeanCondition)

   WebServiceTemplateAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.oxm.Marshaller' (OnClassCondition)

   WebServicesAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.ws.transport.http.MessageDispatcherServlet' (OnClassCondition)

   WebSessionIdResolverAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'reactor.core.publisher.Mono' (OnClassCondition)

   WebSocketMessagingAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer' (OnClassCondition)

   WebSocketReactiveAutoConfiguration:
      Did not match:
         - @ConditionalOnWebApplication did not find reactive web application classes (OnWebApplicationCondition)

   WebSocketServletAutoConfiguration.JettyWebSocketConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'org.eclipse.jetty.websocket.jakarta.server.config.JakartaWebSocketServletContainerInitializer' (OnClassCondition)

   WebSocketServletAutoConfiguration.UndertowWebSocketConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'io.undertow.websockets.jsr.Bootstrap' (OnClassCondition)

   XADataSourceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'jakarta.transaction.TransactionManager' (OnClassCondition)


Exclusions:
-----------

    None


Unconditional classes:
----------------------

    org.springframework.boot.autoconfigure.context.ConfigurationPropertiesAutoConfiguration

    org.springframework.boot.autoconfigure.context.LifecycleAutoConfiguration

    org.springframework.boot.autoconfigure.context.PropertyPlaceholderAutoConfiguration

    org.springframework.boot.autoconfigure.availability.ApplicationAvailabilityAutoConfiguration

    org.springframework.boot.autoconfigure.info.ProjectInfoAutoConfiguration



2023-05-04T10:49:25.786+09:00 TRACE 8776 --- [           main] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'resourceHandlerMapping'
2023-05-04T10:49:25.788+09:00  INFO 8776 --- [           main] com.example.demo.DemoApplication         : Started DemoApplication in 1.065 seconds (process running for 1.306)
2023-05-04T10:49:25.789+09:00 DEBUG 8776 --- [           main] o.s.b.a.ApplicationAvailabilityBean      : Application availability state LivenessState changed to CORRECT
2023-05-04T10:49:25.790+09:00 DEBUG 8776 --- [           main] o.s.b.a.ApplicationAvailabilityBean      : Application availability state ReadinessState changed to ACCEPTING_TRAFFIC
2023-05-04T10:49:26.780+09:00 DEBUG 8776 --- [nio-8080-Poller] org.apache.tomcat.util.net.NioEndpoint   : timeout completed: keys processed=0; now=1683164966777; nextExpiration=0; keyCount=0; hasEvents=false; eval=false
2023-05-04T10:49:27.780+09:00 DEBUG 8776 --- [nio-8080-Poller] org.apache.tomcat.util.net.NioEndpoint   : timeout completed: keys processed=0; now=1683164967780; nextExpiration=1683164967777; keyCount=0; hasEvents=false; eval=false
```
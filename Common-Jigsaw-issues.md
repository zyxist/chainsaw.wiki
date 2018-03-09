## JUnit 5 tests with Mockito

Directory layout:

* `/src/main/java`
    * `/com/example/mypkg/`
        * `MyClass.java`
        * `AnotherClass.java`
    * `module-info.java`
* `/src/test/java`
    * `/com/example/mypkg/`
        * `MyClassTest.java`
        * `AnotherClass.java`
* `build.gradle`

Build script:

```groovy
plugins {
    id 'java'
    id 'idea'
    id 'com.zyxist.chainsaw' version '0.3.0'
}
apply plugin: 'org.junit.platform.gradle.plugin'

javaModule.extraTestModules = ['org.mockito']

junitPlatform {
   // JUnit configuration here
}

dependencies {
    testCompile('org.junit.jupiter:junit-jupiter-api:' + junitVersion)
    testCompile('org.mockito:mockito-core:' + mockitoVersion)
    testRuntime('org.junit.jupiter:junit-jupiter-engine:' + junitVersion)
}

```

Note: most recent Gradle versions offer a built-in support for JUnit 5. The DSL syntax is limited as of 4.6, when compared to the JUnit plugin, but it is expected to get better. Check whether you actually need the JUnit plugin.

## Dagger

[Dagger](https://google.github.io/dagger/) is a dependency injection framework that resolves dependencies at compile-time. It is a reference example of working with code generators, and annotation processors.

```groovy
apply plugin: 'java'
apply plugin: 'idea'
apply plugin: 'com.zyxist.chainsaw'
apply plugin: 'net.ltgt.apt'

javaModule.hacks {
    patches('com.google.code.findbugs:jsr305', 'javax.annotation:jsr250-api')
}

sourceSets {
    main {
        java {
            srcDirs = ['src/main/java', 'build/generated/source/apt/main']
        }
    }
}

dependencies {
    patch 'com.google.code.findbugs:jsr305:1.3.9'

    compile 'com.google.dagger:dagger:2.11'
    compile 'javax.annotation:jsr250-api:1.0'

    annotationProcessor 'com.google.dagger:dagger-compiler:2.11'
    annotationProcessor 'javax.annotation:jsr250-api:1.0'
}
```

Module descriptor:

```groovy
module com.example.app {
    requires dagger;
    requires javax.inject;
    requires java.compiler;
}
```

Note: `apt` plugin must be applied AFTER Chainsaw!

## Guice

[Guice 4.2](https://github.com/google/guice) requires just one hack to be applied, due to illegal reflective access to JDK classes:

```groovy
apply plugin: 'application'
apply plugin: 'idea'
apply plugin: 'com.zyxist.chainsaw'

javaModule.hacks {
    opens('java.base', 'java.lang', 'com.google.guice')
}

dependencies {
    compile 'com.google.inject:guice:4.2.0'
}
```

## Dealing with JSR305

Many popular Java libraries use `jsr305.jar` which illegally adds extra (non-standard) annotations to `javax.annotation` package. In Jigsaw, only one module can be an owner of a package, and in this case, the official JSR-250 JAR has a priority. In addition, there is also an optional, deprecated module `java.xml.ws.annotation` in JDK, which contains a subset of annotations from JSR-250.

To use JSR-305 and JSR-250 together in the same project, you must patch them:

```groovy
javaModule.hacks {
    patches('com.google.code.findbugs:jsr305', 'javax.annotation:jsr250-api')
}

dependencies {
    patch 'com.google.code.findbugs:jsr305:1.3.9'
    compile 'javax.annotation:jsr250-api:1.0'
}
```

Module descriptor:

```
module com.example.app {
    requires jsr250.api; // warning: unstable automatic module name derived from JAR name!
}
```

Do not add `requires 'java.xml.ws.annotation'` to your module descriptor - it will cause a conflict with JSR-250. It addition, it is deprecated and will be removed in future Java versions.

## Ratpack HTTP server

[Ratpack 1.5](https://github.com/ratpack/ratpack) is delivered as a set of JAR archives. Unfortunately, they contain numerous package splits (the same package can be found in more than one archive), which makes it impossible to create even automatic modules from them. To deal with it, we need to choose one representative dependency that would be our "Ratpack module root", and then patch it with all other archives:

```groovy
javaModule.hacks {
    patches('io.ratpack:ratpack-core', 'io.ratpack:ratpack-base')
    patches('io.ratpack:ratpack-exec', 'io.ratpack:ratpack-base')
    // etc...
}

dependencies {
    compile 'io.ratpack:ratpack-base:1.5.4'
    patch 'io.ratpack:ratpack-core:1.5.4'
    patch 'io.ratpack:ratpack-exec:1.5.4'
    // .. etc
}
```

The module descriptor would require just one module:

```java
module com.example.app {
    requires ratpack.base;
}
```

Note that this is a temporary setup that artifically combines all Ratpack projects into a single module with unstable name. The support for Jigsaw is planned for the future versions of the project.

## Code generation

If you use an annotation processor to generate some Java code, annotate your generated class with `javax.annotation.processing.Generated` annotation, which is available since Java 9. It requires to add `java.compiler` module to your module descriptor:

```java
module com.example.app {
   requires java.compiler;
}
```

Another alternative is to use `javax.annotation.Generated`, but the one that comes from `jsr250` dependency. Do not add `java.xml.ws.annotation` to your module descriptor, because this module is deprecated and scheduled to removal in future Java versions.

It is also possible to write a code generator that detects whether `javax.annotation.processing.Generated` is available, and generates the code suitable either for Java 9 or older releases.
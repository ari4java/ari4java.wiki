# ARI4Java Wiki
The Asterisk REST Interface (ARI) bindings for Java.

## Getting Started
The easiest way is using Gradle:
```
repositories {
    maven {
        url  "https://dl.bintray.com/ari4java/maven" 
    }
    mavenCentral()
    jcenter()
}

dependencies {
    compile 'ch.loway.oss.ari4java:ari4java'
}
```
The [Weasels example code](https://github.com/l3nz/ari4java/blob/master/src/test/java/ch/loway/oss/ari4java/sandbox/sample/Weasels.java) is a good starting point on how to use the library


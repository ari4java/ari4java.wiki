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


### TODO tidy up : Dump from project README ...

- Want to run a ready-made Asterisk image? This will make your life easier when developing! get
  yours from https://github.com/l3nz/whaleware/tree/master/examples/asterisk-load-test


## Building
The code here is partially hand-written and partially generated out of Swagger definitions.
- "src/main/java" contains Java code to be released (manually and automatically generated). 
- "src/main/generated" Are all automatically generated classes, they should not be hand-edited. 
- "src/test/java/" contains test cases for "src/main/java"
- "codegen/" is a gradle sub-project that generates code in "src/main/generated"
The easiest way to build is simply using the Gradle Wrapper script supplied.
```
./gradlew clean build
```
This will generate, compile, test and package the current version.
You'll find the resulting jar file under the `build/libs` folder.

## Useful links
* Asterisk REST Interface wiki: https://wiki.asterisk.org/wiki/pages/viewpage.action?pageId=29395573
* Asterisk 16 ARI docs: https://wiki.asterisk.org/wiki/display/AST/Asterisk+16+ARI
* Asterisk-app-dev archives: http://lists.digium.com/pipermail/asterisk-app-dev/


## Similar & Interesting projects
* AstAryPy - a Python library - https://github.com/asterisk/ast-ari-py
* AsterNET.ARI	- C# / .NET - https://github.com/skrusty/AsterNET.ARI
* node-ari-client - JavaScript (node) - https://github.com/asterisk/node-ari-client
* phpari - PHP - http://www.phpari.org/
* asterisk-ari-client - Ruby - https://github.com/svoboda-jan/asterisk-ari

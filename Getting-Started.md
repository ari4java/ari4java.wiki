This Getting Started tutorial aims at showing a number of things:

* Setting up Asterisk for working with ARI
* Connecting to ARI
* Running a simple call
* Showing how you could make it all non-blocking
* Showing how to get the events websocket

Enough to get us started!

## Asterisk Setup
Edit `/etc/asterisk/ari.conf` and create a user `ari4java` that we will use for connecting.
```
[general]
enabled = yes

[ari4java]
type = user
read_only = no
password = yothere
password_format = plain
```
Edit `/etc/asterisk/http.conf` and turn on the embedded HTTP server.
```
[general]
enabled=yes
bindaddr=0.0.0.0  
bindport=8088
```
Reload Asterisk and connect to its CLI; if all goes well you should see:
```
localhost*CLI> ari show users
r/o?  Username
----  --------
No    ari4java
```

## Java Code

We suggest using Gradle, so in your `build.gradle`
```
plugins {
    id 'java'
}

repositories {
    maven {
        url  "https://dl.bintray.com/ari4java/maven" 
    }
    mavenCentral()
    jcenter()
}

dependencies {
    compile 'ch.loway.oss.ari4java:ari4java:0.8.1'
}
```
### Connecting to ARI

First create an ARI object that acts as your master connector.
```java
ARI ari = ARI.build("http://192.168.56.44:8088/", "test-app", "ari4java", "yothere", AriVersion.IM_FEELING_LUCKY);
```
Assuming `192.168.56.44` is the IP of your Asterisk server. Using `AriVersion.IM_FEELING_LUCKY` is not recommended as we try determine the version it is better to use a specific version like `AriVersion.ARI_5_0_0` see the [Asterisk Version to ARI Version](https://github.com/l3nz/ari4java/wiki/Asterisk-Version-to-ARI-Version) page.

### Simple blocking call
The easiest thing we can do is a synchronous query to list active channels.
```java
List<Channel> channels = ari.channels().list().execute();
```
Please note that what we get back is Java objects, not just JSON blobs.
Everything is strongly typed.

### Simple non-blocking call
A non-blocking way is also available by supplying a callback to the execute.
```java
ari.channels().list().execute(new AriCallback<List<Channel>>() {
    @Override
    public void onSuccess(List<Channel> result) {
        // code to handle the result ...
    }
    @Override
    public void onFailure(RestException e) {
        e.printStackTrace();
    }
});
```

### Events websocket
ARI produces events that your application needs to respond to this is how
```java
ari.events().eventWebsocket("test-app").execute(new AriWSCallback<Message>() {new AriWSCallback<List<Channel>>() {
    @Override
    public void onSuccess(List<Channel> result) {
        // code to handle the result ...
    }
    @Override
    public void onFailure(RestException e) {
        e.printStackTrace();
    }
    @Override
    public void onConnectionEvent(AriConnectionEvent event) {
        // if you wish to know the status (connected/disconnected) of the WS connection
    }
});
```

Happy hacking!
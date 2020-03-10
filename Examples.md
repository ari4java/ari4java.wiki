The [examples folder](https://github.com/l3nz/ari4java/tree/master/examples) has some examples to get you quickly oriented with ARI4Java, please make sure your read the [Understanding ARI](https://github.com/l3nz/ari4java/wiki/Getting-Started/_edit#understanding-ari) on Getting Started page.

## Weasels
Dialling 999 from a connected phone simply plays the "Weasels have eaten our phone system" prompt when receiving a `StasisStart` event then hangs up.
The app will stay running for 5 minutes before it exits.

Setup Asterisk as per the [Getting Started - Asterisk Setup](https://github.com/l3nz/ari4java/wiki/Getting-Started#asterisk-setup) and add an entry in your dialplan to start the stasis app:

`/etc/asterisk/extensions.conf`
```
exten => 999,1,Answer()
exten => 999,2,Stasis(weasels-app)
```

The program has 3 arguments: `url`, `user` & `pass` so to run with Gradle in the example folder
```
./gradlew runWeaselsExample --args='"http://192.168.56.44:8088/" ari4java yothere'
```
See the [source code](https://github.com/l3nz/ari4java/blob/master/examples/src/main/java/ch/loway/oss/ari4java/examples/Weasels.java)

## ConnectAndDial
...
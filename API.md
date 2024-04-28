# RedisBungee Java API

## API stability ##

In general, API-breaking changes are only introduced for new major releases (e.g. 0.2.5 to 0.3).

## Jitpack repo setup ##

[![](https://jitpack.io/v/ProxioDev/redisbungee.svg)](https://jitpack.io/#ProxioDev/redisbungee)

Since RedisBungee uses jitpack, we need to setup jitpack repository in the project

* maven
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
* gradle (kotlin dsl)
```kotlin
repositories {
    maven("https://jitpack.io/")
}
```

### For Bungeecord / waterfall
We need to import the RedisBungee-Bungee Module

* maven
```xml
	<dependency>
	    <groupId>com.github.proxiodev.redisbungee</groupId>
	    <artifactId>RedisBungee-Bungee</artifactId>
	    <version>VERSION</version>
	    <scope>provided</scope>
	    <!-- <classifier>all</classifier>  USE THIS IF YOU WANT TO USE INCLUDED JEDIS LIB BECAUSE OF RELOCATION -->
	</dependency>
	
```
* Gradle kotlin dsl
```
implementation("com.github.ProxioDev.redisbungee:RedisBungee-Bungee:0.11.0")

// USE THIS IF YOU WANT TO USE INCLUDED JEDIS LIB BECAUSE OF RELOACTION AND REMOVE THE ABOVE STATEMENT
implementation("com.github.ProxioDev.redisbungee:RedisBungee-Bungee:0.11.0:all") {
        exclude("redis.clients", "jedis")
}
```
then in your project plugin.yml add `RedisBungee` to `depends` like this
```yaml
name: "yourplugin"
main: your.main.class
version: 1.0.0-SNAPSHOT
author: idk
depends: [ RedisBungee ]
```

### For velocity

* maven
```xml
	<dependency>
	    <groupId>com.github.proxiodev.redisbungee</groupId>
	    <artifactId>RedisBungee-Velocity</artifactId>
	    <version>VERSION</version>
	    <scope>provided</scope>
	    <!-- <classifier>all</classifier>  USE THIS IF YOU WANT TO USE INCLUDED JEDIS LIB BECAUSE OF RELOCATION -->
	</dependency>
```
* gradle (kotlin dsl)

```
implementation("com.github.ProxioDev.redisbungee:RedisBungee-Velocity:0.11.0")

// USE THIS IF YOU WANT TO USE INCLUDED JEDIS LIB BECAUSE OF RELOACTION AND REMOVE THE ABOVE STATEMENT
implementation("com.github.ProxioDev.redisbungee:RedisBungee-Velocity:0.11.0:all") {
        exclude("redis.clients", "jedis")
}
```

then to make your plugin depends on RedisBungee, make sure your plugin class Annotation have `@Dependency(id = "redisbungee")` like this
```java
@Plugin(
  id = "myplugin",
  name = "My Plugin",
  version = "0.1.0-beta",
  dependencies = {
    @Dependency(id = "redisbungee")
  }
)
public class PluginMainClass {

}
```

### Access the API

Each platform got it own RedisBungeeAPI class [for example velocity'](https://github.com/ProxioDev/RedisBungee/blob/main/RedisBungee-Velocity/src/main/java/com/imaginarycode/minecraft/redisbungee/RedisBungeeAPI.java) which implements [AbstractRedisBungeeAPI](https://github.com/ProxioDev/RedisBungee/blob/main/RedisBungee-API/src/main/java/com/imaginarycode/minecraft/redisbungee/AbstractRedisBungeeAPI.java)

```java
RedisBungeeAPI api = RedisBungeeAPI.getRedisBungeeApi();

int playerCount = api.getPlayerCount(); // network players count

String proxyId = api.getProxyId(); // Current proxy id

// lets kick a player in the network, message uses Adventure api component class

UUID player = api.getUuidFromName("Ham1255"); // uses uuid cache if username for uuid exists

api.kickPlayer(player, Component.text("lmao, you got kicked"));

// you can view classes / java docs for more info about methods in API

```


### Javadocs

* API: https://ci.limework.net/RedisBungee/RedisBungee-API/build/docs/javadoc/
* Velocity: https://ci.limework.net/RedisBungee/RedisBungee-Velocity/build/docs/javadoc/
* Bungeecord: https://ci.limework.net/RedisBungee/RedisBungee-Bungee/build/docs/javadoc/






## Plugin Messaging (Bukkit or any downstream server) ##

From Bukkit, you can access some RedisBungee functionality via the plugin messaging API. RedisBungee listens on its own plugin messaging channels

- 'legacy:redisbungee' or 'redisbungee' for pre 1.13
- RedisBungee

and expects all messages in Data{Input,Output}Stream format.

### Examples ###

**Sending messages**

    ByteArrayDataOutput out = ByteStreams.newDataOutput();
    out.writeUTF("PlayerCount");
    out.writeUTF("ALL");
    player.sendPluginMessage(MyPlugin.getInstance(), "RedisBungee", out.toByteArray());
    
**Deserializing ServerPlayers results**

    private Multiset<String> deserializeNoMembers(ByteArrayDataInput input) {
        int collectionSize = input.readInt();
        Multiset<String> multiset = HashMultiset.create();
        for (int i = 0; i < collectionSize; i++) {
            String in = input.readUTF();
            int cnt = input.readInt();
            multiset.setCount(in, cnt);
        }
        return multiset;
    }
 
    private Multimap<String, String> deserializeWithMembers(ByteArrayDataInput input) {
        int collectionSize = input.readInt();
        Multimap<String, String> multimap = HashMultimap.create();
        for (int i = 0; i < collectionSize; i++) {
            String in = input.readUTF();
            int cnt = input.readInt();
            for (int i1 = 0; i1 < cnt; i1++) {
                String in2 = input.readUTF();
                multimap.put(in, in2);
            }
        }
        return multimap;
    }
    
**Definitions**

- Player
	- Username or UUID (Java or Mojang-style)

**Commands**

| Subchannel  	| Arguments  		| Response  																			| Notes	|
|---			|---				|---																					| --- 	|
| PlayerList  	| Server or ALL		| The command returned (but see the notes), then a comma-separated list of players.		| Due to a bug (fixed in 0.3.2), the first string of the response was **Players**, not **PlayerList**.		|
| PlayerCount  	| Server or ALL		| The command returned, then the number of players found.  								|		|
| LastOnline  	| See `Definitions`	| The command returned, then a long specified by the output of the [getLastOnline()](https://ci.limework.net/RedisBungee/RedisBungee-API/build/docs/javadoc/com/imaginarycode/minecraft/redisbungee/AbstractRedisBungeeAPI.html#getLastOnline(java.util.UUID)) API. |		|
| Proxy  		| *none*			| The command returned, then the proxy's name  											| Introduced in 0.3.6 (June 29, 2015)		|
| ServerPlayers | COUNT or PLAYERS	| The command returned, then the type specified, then a serialized multimap  			| Introduced in 0.3.6 (June 29, 2015)  	|


## Redis PubSub ##

~~RedisBungee supports Redis PubSub. PUBLISH a command to `redisbungee-allservers` to a BungeeCord command on all servers, or `redisbungee-<SERVERID>` to invoke the command on just one server. You can also listen on a separate PubSub channel and handle the PubSubMessageEvent event for it, starting with RedisBungee 0.3. See the [registerPubSubChannels()](http://ci.md-5.net/job/RedisBungee/javadoc/com/imaginarycode/minecraft/redisbungee/RedisBungeeAPI.html#registerPubSubChannels(java.lang.String...)), [unregisterPubSubChannels()](http://ci.md-5.net/job/RedisBungee/javadoc/com/imaginarycode/minecraft/redisbungee/RedisBungeeAPI.html#unregisterPubSubChannels(java.lang.String...)) and [PubSubMessageEvent](http://ci.md-5.net/job/RedisBungee/javadoc/com/imaginarycode/minecraft/redisbungee/events/PubSubMessageEvent.html).~~
no longer needed to register a channel after 0.12.0 due switch to streams

If you are invoking a command, make sure that the sender is an instance of `RedisBungeeCommandSender`!

## Not recommended: Tinkering with RedisBungee's datasets ##

While this is possible, doing so will cause problems when RedisBungee's data schema changes (which is sometimes quite often). A good example of this is the 0.2.x to 0.3.x transition, when UUIDs were stored instead of usernames. RedisBungee does everything humanely possible to hide its internals from other plugins, so backend changes can be made with ease.
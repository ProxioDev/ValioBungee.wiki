Installing RedisBungee and connecting it to your other proxies is easy.

## Requirements ##

- A 'redis' or 'valkey' or 'keydb 'server 
	- Redis after version 7.2.4 is no longer free and opensource here is some alternatives
		- 'valkey' https://valkey.io/
		- 'keydb' https://docs.keydb.dev
- A proxy
	- Velocity
	- Bungeecord, Waterfall
	
- Properly synchronized time between all your proxies. RedisBungee will have problems when your system time is around 30 seconds earlier than another Bungee's. Configuring NTP will usually take care of this for you.



# Supported Redis versions
| Redis version       | Supported    |
|:-------------------:|:------------:|
|     6 1.x and below | &#x2716;     |
|     6.2.x           | &#x2714;     |
|     7.x.x           | &#x2714;     |


## Installation ##

1. Download RedisBungee for your proxy platform from https://github.com/ProxioDev/ValioBungee/releases
2. install the plugin into the plugins folder
3. configure the proxy SEE [Configuration](https://github.com/ProxioDev/ValioBungee/wiki/Configuration)

## Storage
The "storage" section is how 2FA+ stores long-term data. Let's break the section down.

```YAML
storage:
```
The "method" is how the data will be stored. The current storage methods are outlined [here](https://github.com/egg82/2FAPlus/wiki/Installation#storage).
```YAML
  method: 'sqlite'
```
The "data" section gives a way to connect to a remote database and defines how the data is organized. You may specify a remote database address, username, password, whether or not to use SSL, and in the case of MongoDB the connection prefix and uri.

You may also specify the database name (which in the case of remote databases will need to be created first) and table prefix (in case you want to use a "global" database.)
```YAML
  data:
    address: '127.0.0.1:3306'
    database: '2faplus'
    prefix: '2faplus_'
    username: ''
    password: ''
    ssl: false

    mongodb:
      collection-prefix: ''
      connection-uri: ''
```
The "settings" section allows setting the number of connections in the pool and various connection timeout, lifetime, and encoding settings.

The "max-pool-size" is the maximum number of connections the plugin will make to a given database. The "min-idle" is the minimum number of connections the plugin will keepalive after non-use. It's generally good practice to keep these two numbers the same.

The "max-lifetime" is how long a connection will live for before being re-created, and "timeout" is how long the plugin will wait before giving up on a new connection. Generally, you won't need to touch these, but if your database setup is different then you may want to have a second look.

Similarly, the "properties" section defines what encoding to use and whether or not to use Unicode. Generally, you won't need to change these, but they're here if you do.
```YAML
  settings:
    max-pool-size: 2
    min-idle: 2
    max-lifetime: 1800000 # 30 minutes
    timeout: 5000 # 5 seconds

    properties:
      unicode: true
      encoding: 'utf8'
```

## Redis/RabbitMQ
The "Redis" and "RabbitMQ" sections allow you to connect to an existing Redis or RabbitMQ installation so they may be used for cache storage or to push instant updates across servers.

If you use Redis, set "enabled" here to true and fill in the address (+port, if needed) and password (if needed) for the Redis installation.
```YAML
redis:
  enabled: false
  address: '127.0.0.1:6379'
  password: ''
```
If you use RabbitMQ, set "enabled" here to true and fill in the address (+port, if needed) and username/password for the Rabbit installation.
```YAML
rabbitmq:
  enabled: false
  address: '127.0.0.1:5672'
  username: 'guest'
  password: 'guest'
```

## Services
2FA+ uses multiple services to give you more options for setting 2-factor auth up for your server.

### Authy
[Authy](https://authy.com/) is the easiest to set up and most convenient for your staff and players. It's a multi-platform project and is extremely easy to use. The downside is it's a little bit harder to add a new user to the plugin. (requires knowing the player's phone number)

The Authy services requires [creating an API key](https://www.twilio.com/docs/authy/twilioauth-sdk/quickstart/obtain-authy-api-key) and then adding that key into the "authy" section of the config.
```YAML
authy:
  key: ''
```

### OTP
OTP ([TOTP](https://tools.ietf.org/html/rfc6238) and [HOTP](https://tools.ietf.org/html/rfc4226)) is slightly more difficult to set up and will be only very slightly less convenient for staff and players. The upside is that's it's very easy to register a new player with the system, and once set up on the player's end it's easy to use as well.

OTP is standard and supported by all major 2FA apps such as [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=en_US), [Duo](https://duo.com/), the [Authy app](https://authy.com/), and more.

OTP comes enabled by default, but you may wish to change the "issuer" to your server/network's name. You may also wish to change the "digits" to a reasonable number of your choice.
```YAML
otp:
  digits: 6
  issuer: '2FAPlus'
```

"digits" is how many numbers will be generated with OTP (6 is usually a good default). For example, 6 will generate a code like "123 456", 7 will generate a code like "12 345 67", and so on.

The "issuer" is the name that will appear on OTP apps such as the ones listed above.

## 2FA

### Ignore list
The "ignore" list is a list of IPs or UUIDs that bypass 2FA. This will skip checking for any player that connects from any IP defined here, or any player with a UUID defined here.

### WARNING

**Adding to this  list will SIGNIFICANTLY decrease security, since anyone connecting from these IPs (or with these UUIDs) will completely bypass the system. Seriously, think long and hard before using this list.**

**By using this plugin, you are trading some convenience for security. By trading some of that back all you've done is gained the worst of both worlds.**
```YAML
  ignore:
  - '127.0.0.1'
  - 'localhost'
  - '::1'
# - '069a79f4-44e9-4726-a5be-fca90e38aaf5' #Notch
```

## General
These are some general/misc options that you may or may not want to play with.

The "cacheTime" defines how long IPs and results are kept in memory for. This is useful for preventing many sequential lookups to the database or Redis from a single player constantly re-connecting to the server. Generally, the in-memory cache will expire itself, but it's good to keep this time low in case there are any problems with desync or results becoming stale.
```YAML
cacheTime: '1minute'
```
Enabling "debug" will tell the plugin to print a LOT more information about its actions to the console. This is very useful when debugging the plugin or trying to figure out why you're getting a particular result from a particular player.
```YAML
debug: false
```
The "threads" option tells the plugin how many threads should be used in total when contacting the sources. Generally, 4 is a good number, but more threads can mean less time spent waiting for results. Or it can be terrible for performance. Consult a good Java programmer before changing this value.
```YAML
threads: 4
```
This section defines whether or not the plugin will send usage and error stats to the author. Usage stats are provided to [bstats](https://bstats.org/) and error reports are sent to [GameAnalytics](https://gameanalytics.com/).
```YAML
stats:
  usage: true
  errors: true
```
This section defines whether or not the plugin checks for updates, and whether or not players with the "2faplus.admin" permission node are notified of updates on login.
```YAML
update:
  check: true
  notify: true
```
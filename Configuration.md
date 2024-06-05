If you dont change the configuration path the `evelon-connection-credentials.json` will be created in the home folder.
![image](https://github.com/HttpMarco/evelon/assets/57632174/a326e9a9-2f69-48bb-a2ba-78066826e4ac)

## Information for Paper, Spigot, Velocity, Bungeecord etc...
If you use Evelon on Paper, Spigot, Velocity, Bungeecord etc then the `evelon-connection-credentials.json` will be created in the same folder as the `runnable.jar` is.
![image](https://github.com/HttpMarco/evelon/assets/57632174/5ed4153b-ba7f-4460-8729-93f5c40e0138)

# Change path
If you dont want to use the default Path, just set the Path with following line:
```java
var path = Path.of("/path/to/file/evelon.json").toAbsolutePath();
path.toFile().mkdirs();
ConnectionAuthenticationPath.set(path.toString());
```
Dont forget to create the directory before you use this line 🥇 
###The Plugin class
The Plugin class is the base class used to make a plugin.

###Plugin Manifest
The [Manifest](https://github.com/mak001/IRCBot-2/blob/master/src/com/mak001/ircbot/api/Manifest.java) is required for a plugin to be recognized as a valid plugin. Any plugin that was found but did not have a Manifest will not be loaded, and therefore will not be run. The required fields of the manifest are author names and the name of the plugin. An example of a valid bare minimum Manifest:
```java
@Manifest(authors = { "mak001" }, name = "Basic Plugin Manifest")
```

Optional fields are description, version, and website. The description and website fields are String objects, while version is a double. An example of a full Manifest:
```java
@Manifest(authors = { "mak001", "mak002" }, name = "Full Plugin Manifest", 
       description = "A manifest with all the optional fields filled out.", 
       website = "example.com", version = 1.0)
```
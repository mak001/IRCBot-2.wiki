Commands are useful for responding to specific things users want to look up, or use. Commands an be created in several ways. Every way to create a command requires the parent plugin, a command String (or String array), and a CommandAction.
```java
//The simplest way to create a command with only one trigger
Command(Plugin plugin, String command, CommandAction commandAction);

//the simplest way to create a command with multiple triggers
Command(Plugin plugin, String[] command, CommandAction commandAction);
```

Using a permission String can limit which users can use a specific command.
```java
//creates a plugin with a permission users have to pass before it will trigger
Command(Plugin plugin, String command, String permission, CommandAction commandAction);

//creates a plugin with multiple triggers and a permission users have to pass before it will trigger
Command(Plugin plugin, String[] command, String permission, CommandAction commandAction);
```


###CommandAction
####onCommand()


####onHelp()
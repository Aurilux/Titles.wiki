If your titles aren't showing up in-game, here a a few common examples that could be the cause.

# Comments in the title json
Unlike Java (the programming language in which Minecraft is written in), json doesn't have a comment syntax. In Java, lines that start with "//", or are surrounded by "*/ /*", aren't read by the language compiler and are there just for humans to understand, often to leaves themselves notes.
```java
// Just prints the supplied string to the console
// jsons don't like these comments
public void someMethod1(String s) {
    System.out.print(s);
}

/*
   Just prints the supplied string to the console
   jsons don't like these comments either
*/
public void someMethod2(String s) {
    System.out.print(s);
}
```
The example json provided in the mod includes Java-like comments to help explain the needed json values for titles. However, if you copied the example json directly to your own titles, it'll include the commented lines which will cause Minecraft to stop processing the json thereby adding them to the mod.

So just make sure all the lines that begin with "//" are removed from the title json.

# Mod Prefix on Custom Titles
If you are using commands to add or remove your custom titles, but don't see them in the list, try finding them by searching for "titles:[custom_title_name]". Each native title (titles added by their own mods), are prefixed with their mod ID to prevent naming conflicts. To align with that strategy and other functions of the mod such as searching, the "titles:" prefix is added to all custom titles.

# Illegal Character in JSON title
Vanilla Minecraft will only accept jsons titled with acceptable characters. They are a-z, A-Z, 0-9, and ".", "-", and "_". If it finds any of those characters in the json's title, it will ignore the entire json.

# Missing or Incorrect pack.mcmeta File
Each datapack requires a pack.mcmeta file to work. What it should look like, plus which "pack_format" it should be is explained [here](https://minecraft.fandom.com/wiki/Data_pack).

# Removing a Title
Just like with advancements, to remove a title include a json in your datapack named exactly the same as the title you want removed, but remove all the values in the curly brackets (these {}).
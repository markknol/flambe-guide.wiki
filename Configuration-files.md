<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
### :page_facing_up: Working with XML, JSON or INI files

If you want to store your levels or settings in a file, you have multiple options to grab them. All you need is to use the `getFile()` on your [[assetpack|Working with assets]], which returns the file content as String. 

##### :page_facing_up: Working with XML files
Let's say you have this _settings.xml_ in your assetpack.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings>
   <game>
     <name>My Game</name>
     <version>3.1</version>
   </game>
</settings>
```
Then you can access the info like this:
```js
var myXML = new Fast(Xml.parse(pack.getFile("settings.xml").toString()).firstElement());	
trace(myXML.node.game.node.name.innerData); // output : My Game
trace(myXML.node.game.node.version.innerData); // output : 3.1
```
> Read more on <a href="http://haxe.org/doc/cross/xml">XML</a> or <a href="http://haxe.org/doc/advanced/xml_fast">xml.Fast</a> on haxe.org.

##### :page_facing_up: Working with JSON files
Let's say you have this _settings.json_ in your assetpack.
```json
{
  "settings": {
      "game": {
          "name": "My Game",
          "version": 3.1
      }
   }
}
```
Then you can access the info like this:
```js
var myJson:Dynamic = Json.parse(pack.getFile("settings.json").toString());
trace(myJson.settings.game.name);  // output : My Game
trace(myJson.settings.game.version); // output : 3.1
```

##### :page_facing_up: Working with INI configuration files
Flambe has a .ini file parser. Let's say you have this _settings.ini_ in your assetpack.
```ini
[game]
name="My Game"
version=3.1
```
Then you can access the info like this. A path is a section and key name separated by a dot. A path without a dot is assumed to be in the main section.
```js
var myConfig:MessageBundle = MessageBundle.parse(pack.getFile("settings.ini").toString());
trace(myConfig.get("game.name")); // output : My Game
trace(myConfig.get("game.version")); // output : 3.1
```
> Want multi-language configuration? Read [[Multi-language assets|Working-with-assets#multi-language-assetpacks]]
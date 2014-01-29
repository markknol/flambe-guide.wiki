Flambe has very smart concept of working with assets, if you understand it allows you to quickly change add or replace assets.
## Assetpacks
You should put all your assets inside your _projectfolder/assets_. 
Inside the assets folder you can create directories. These are your <em>assetpacks</em>. You have to load them separately. In the default flashdevelop project, you have one assetpack called "global", If you want to load assets later on, create a different folder (assetpack). 
When you have loaded an assetpack, all files in it are instantly available which is pretty nice. If you want to exclude file under some conditions, you also have to use other assetpacks so organize your folder wisely.
<br/><br/>
Inside the assetpack, you can dump images/sounds and other files. 
Anything that is dumped in your assetpack folder, is included when you load it. 

#### When you compile, assets are copied to the deploy folder and a list of assets is created internally.
All assets are moved to <em>deploy/web</em> after compilation. 
You should never mess in that <em>deploy/web</em> folder, they are overwritten on a compile AND you can get runtime errors if files missing in that folder, because then you broke the 'list of assets'.
To have a clean <em>deploy/web</em> folder, you can safely remove it before a compile. SVN users; double-check if all your files are committed.

> <font color=red>Important note</font> If you removed/changed/moved/renamed a file, you should always <strong>recompile</strong>+test if it still works. 

### How to load an assetpack 
A Manifest object lists assets and where they can be found. Typically `Manifest.build()` is used to
create a Manifest from files in the project's assets directory, but they can also be dynamically
constructed, to load assets from other sources over the web.
```js
var loader = System.loadAssetPack(Manifest.build("foldername"));
loader.progressChanged.connect(function () {
  trace("Download progress: " + (loader.progress/loader.total));
});
loader.get(function (pack) {
  // Download complete, use the pack to start the game
});
```

### Get textures from assetpack
```js
var texture = pack.getTexture("myImage"); // returns the texture of myImage.jpg or myImage.png from the assetpack
```
> To show the actual image, read [[Working with images]].

### Get a sound from assetpack
Tou have to encode all image in supported formats: m4a, mp3, ogg. Flambe will auto-magically select the right sound for the current platform, so no need to add an extension. 
```js
var sound = pack.getSound("mySound");
```
> To play the sound and control volume and playback, read [[Working with sound]].

### Grab other files from assetpack
Need a JSON/XML or any other extension? Make sure you encode it to JSON or XML, getFile() just returns the file content as String.
```js
var myJson:Dynamic = Json.parse(pack.getFile("data.json").toString());
```
```js
var myXML:XML = Xml.parse(pack.getFile("data.xml").toString());
```

### Load/show external assets
To load external assets, you need to create a manifest, add the urls to it and load the manifest. You need to define a identifier to get it back out of the manifest after loading.
```js
  var manifest = new Manifest();
  manifest.add("textfile", "http://www.mydomain.com/myFile.txt");
  
  // give manifest hint 'Image'; needed since lack of extension
  manifest.add("facebookPhoto", "https://graph.facebook.com/markknol/picture", Image); 
  
  System.loadAssetPack(manifest).get(function (pack) 
  {
	trace(pack.getFile("textfile").toString());
	trace(pack.getTexture("facebookPhoto"));
  });
```
Note; you can have crossdomain issues if the domain doesn't allow others to load content from their server.

# Multi-language assetpacks
To setup multilanguage assetpacks, you need a default assetpack. For example, call the assetpack (folder) "content". Then, use this folder structure:
```
assets/content/ // default
assets/content_nl-NL/ // Dutch
assets/content_en-US/ // English
assets/content_pt-BR/ // Brazilian Portuguese
```
Then use `Manifest.buildLocalized` instead of `Manifest.build` and provide a language code.
```js
// Gets the RFC 4646 language tag of the environment. 
// For example, "en-US", "pt", or null if the locale is unknown
var languageCode = System.locale; 

var loader = System.loadAssetPack(Manifest.buildLocalized("content", languageCode));
loader.get(function (pack) {
  // Download complete. Veel plezier!
});
```
Flambe tries to find a pack suffixed with the closest available variant of the locale. For example, `buildLocalized("foo", "pt-BR")` will first try to load "content_pt-BR", then "content_pt", then just "content".
Note, it does not mix folder content, so the files should be the same in all assetpacks.
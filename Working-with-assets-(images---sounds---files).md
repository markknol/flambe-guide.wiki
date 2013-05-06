Flambe has very smart concept of working with assets, however it can be confusing. 
You should put all your assets inside your projectfolder/assets. 
Inside the assets folder you can create directories. These are your <em>assetpacks</em>. You have to load them separately. So if you want to load assets later on, use a different folder (assetpack). If you want to exclude file under some conditions, you also have to use other assetpacks so organize your folder wisely.
<br/><br/>
Inside the assetpack, you can dump images/sounds and other files. 
Anything that is dumped in your assetpack folder, is included when you load it. 
> <font color=red>Important note</font> If you removed/changed/moved/renamed a file, you should always <strong>recompile</strong>+test if it still works. 

All assets are moved to <em>deploy/web</em> after compilation. 
You should never mess in that <em>deploy/web</em> folder, they are overwritten on a compile AND you can get runtime errors if files missing in that folder!
To have a clean <em>deploy/web</em> folder, you can safely remove it before a compile. SVN users; double-check if all your files are committed.
```js
var loader = System.loadAssetPack(Manifest.build("foldername"));
loader.progressChanged.connect(function () {
  trace("Download progress: " + (loader.progress/loader.total));
});
loader.get(function (pack) {
  // Download complete, use the pack to start the game
});
```

### Show image from assetpack
To show an image, you need a reference to the assetpack. You don't need to mention a file-extension, flambe will find out for you. That makes swapping a jpg for a png very easy. Maximum size for images is <strong>1024x1024</strong>, otherwise you can get performance issues! If you need bigger images, break them into peaces.
```js

var myImage = new ImageSprite(pack.getTexture("myImage"));
System.root.addChild(new Entity.add(myImage)); // add on top of stage

```
### Play a sound
To play a sound over all platforms, you need to save/encode your sound to different extensions (like this: mySound.m4a, mySound.mp3, mySound.ogg). Again, you don't need to add the extension, Flambe will use the right sound for the right platform.
```js
pack.getSound("mySound").play();
```
### Grab other files
Need a JSON/XML or any other extension? Make sure you encode it to JSON or XML, getFile() just returns the file content as String.
```js
var myJson:Dynamic = Json.parse(pack.getFile("data.json"));
```
```js
var myXML:XML = Xml.parse(pack.getFile("data.xml"));
```
### Load/show external images
To show an external image, you need to create a manifest, add the urls to it and load the manifest. You need to define a identifier to get it back out of the manifest after loading. Maximum size for images is <strong>1024x1024</strong>, otherwise you can get performance issues! If you need bigger images, break them into peaces.
```js
var manifest = new Manifest();
  manifest.add("logo", "https://raw.github.com/aduros/flambe/master/tools/embedder/logo.png");
  
  // give manifest hint 'Image'; needed since lack of extension
  manifest.add("facebookPhoto", "https://graph.facebook.com/markknol/picture", Image); 
  
  System.loadAssetPack(manifest).get(function (pack) 
  {
	var myLogo = new ImageSprite(pack.getTexture("myImage"));
	var myProfilePicture = new ImageSprite(pack.getTexture("facebookPhoto"));
	System.root.addChild(new Entity.add(myLogo)); // add on top of stage
	System.root.addChild(new Entity.add(myProfilePicture)); // add on top of stage
  });
```


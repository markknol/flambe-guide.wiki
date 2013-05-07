### Show image from assetpack
To show an image, you need a `ImageSprite` or `PatternSprite` and a `Texture`. You can get textures out of an [[assetpack||Working with assets]]. You don't need to mention a file-extension, Flambe will find out for you. That makes swapping from jpg to png very easy. Maximum size for images is 1024x1024, otherwise you can get performance issues! If you need bigger images, break them into peaces. 
```js
var myImage = new ImageSprite(pack.getTexture("myImage"));
System.root.addChild(new Entity.add(myImage)); // add on top of stage
```
### Load/show external images
To show an external image, you need to create a `Manifest`, add the urls to it and load the manifest using `System.loadAssetPack`. You need to define a unique identifier to get it back out of the manifest after loading.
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
## Restrictions
Maximum size for images is <strong>1024x1024</strong>, otherwise you can get performance issues! If you need bigger images, split them into tiles/peaces.

More information on loading (external) assets and assetpacks, read [[Working with assets]].
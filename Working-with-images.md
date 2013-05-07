
### Show image from assetpack
To show an image, you need a reference to the assetpack. You don't need to mention a file-extension, flambe will find out for you. That makes swapping a jpg for a png very easy. Maximum size for images is 1024x1024, otherwise you can get performance issues! If you need bigger images, break them into peaces. 
```js
var myImage = new ImageSprite(pack.getTexture("myImage"));
System.root.addChild(new Entity.add(myImage)); // add on top of stage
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

More information on loading (external) assets and assetpacks, read [[Working with assets]].
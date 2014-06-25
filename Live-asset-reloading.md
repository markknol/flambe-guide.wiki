<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>Since Flambe 3, you can update assets, and see them change directly in the browser. This works in a debug build. This means when you update images, animations or other files, you don't need to recompile or even press refresh in your browser! :stuck_out_tongue_closed_eyes:

<img src="http://help.stroep.nl/flambe/live-reloading.gif" />

### :recycle: Detect a reload 
You can simply listen to the changed-signal on the [reloadCount of the Asset](https://aduros.com/flambe/api/flambe/asset/Asset.html). 

To test it, place a "my_file.txt" in your assetpack, build the project. Then watch the browser and your trace-console after you make changes in the file, while the project runs in your browser.

```js
// pack refers to an AssetPack
var myFile:File = pack.getFile("my_file.txt");
trace("myFile content: " + myFile.toString());

// connect to reload count to detect asset reload
myFile.reloadCount.changed.connect(function(to:Int, from:Int)
{
	trace("file reloaded. new content: " + myFile.toString());
});
```
> Learn more about using Signals on [[Signal Event System]]
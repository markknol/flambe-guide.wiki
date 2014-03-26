<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
## Tools
Flambe works very close with Flash IDE in combination with Flump.   
Download Flump here: http://threerings.github.io/flump/  
Read the manual: https://github.com/threerings/flump/blob/master/README.md

## Use Flump exported animations in Flambe
First you need to create a animation in Flash. Create a animations.fla. Then create a library-symbol with _actionscript linkage class_ called _"MyAnimation"_, and _base class_ _"flash.display.MovieClip"_. Run and export  Flump ([[more details here|Flump]]). Target the following setup; A assetpack called _"bootstrap"_, and the Flump exported directory called _"animations"_ (matches .fla-name).  This is how the folder structure should look:
```
/assets/
/assets/bootstrap/
/assets/bootstrap/animations/
/assets/bootstrap/animations/atlas0.png
/assets/bootstrap/animations/atlas1.png
/assets/bootstrap/animations/library.json
```
Then, you need this code to create and display your animation. You'll need a [MoviePlayer](https://aduros.com/flambe/api/flambe/swf/MoviePlayer.html). The `MoviePlayer` needs a [Library](https://aduros.com/flambe/api/flambe/swf/Library.html), that is the exported Flump library containing movies and sprites. 
```js
var library = new Library(pack, "animations"); // pack references to an already loaded assetpack 'bootstrap'.
var moviePlayer:MoviePlayer = new MoviePlayer(library);
moviePlayer.loop('MyAnimation'); // start looping the animation with linkage name "MyAnimation"
var entity = new Entity().add(moviePlayer); // add the MoviePlayer-component to the Entity

System.root.addChild(entity); // add on top of stage;
```
* For demo's with implemented animations, check the official [Flambe demos](https://github.com/aduros/flambe-demos/) (for example "monster" or "horses").  
* More information on loading (external) assets and assetpacks, read [[Working with assets]].


A [MoviePlayer](https://aduros.com/flambe/api/flambe/swf/MoviePlayer.html) is a convenient controller to play through multiple different movies. Designed for characters and objects that have a separate Flump symbol for each of their animations, and need to switch between them. The played movies will be added to a new child entity of the owner.

## Get position of element from a specific layer 
From flump-exported animations, you can grab its children via the layer names. 
```js
var moviePlayer:MoviePlayer = owner.get(MoviePlayer);
var movieSprite:MovieSprite = moviePlayer.movie._; // first grab the current playing MovieSprite
var layer:Sprite =  movieSprite.getLayer("Car").get(Sprite); // grabs sprite of layer called "Car"
var matrix:Matrix = layer.getLocalMatrix();
		
trace(matrix.m02, matrix.m12); // outputs x,y position
```

> Looking for a demo project with animation? See <https://github.com/aduros/flambe-demos/tree/master/monster>
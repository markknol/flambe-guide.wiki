#### Understanding AnimatedFloats (x, y, rotation etc..)

<p>Why does <code style='display:inline;padding:0'>movieclip.x = 10</code> does not work? Because of animated floats.
Many properties in Flambe are AnimatedFloats. Using animateTo() on an AnimatedFloat value makes it dead simple to say, spin a sprite or fade out a sound. 
To change the actual value, you should use the underscore.
</p>
### direct set value
```js
movieclip.x._ = 10; 
```
### animate to 10px (absolute)
```js
movieclip.x.animateTo(10, 1, Ease.backInOut); 
```
### animate += 10px (relative)
```js
movieclip.x.animateBy(10, 1, Ease.backInOut); 
```
### Edit global volume
```js
System.volume._ = 0.5;
```
### Get stage width/height
```js
System.stage.width._
System.stage.height._

```
This is possible thanks to Value&lt;Float&gt;, generics in Haxe are great!

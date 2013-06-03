#### Understanding Value wrappers
##### `AnimatedFloat` / `Value<A>` for properties (like x, y, rotation etc..)
`Value<A>` wraps a single value, notifying listeners when the value changes.

Why does `movieclip.x = 10` does not work? Because of AnimatedFloats, which extends `Value<A>`.
Many properties in Flambe are `AnimatedFloat`s. Using `animateTo()` on an `AnimatedFloat` value makes it dead simple to say, spin a sprite or fade out a sound. 
To change the actual value, you should use the underscore.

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
### Value wrappers for several types
```js
System.hidden._ // Bool
System.stage.orientation._ // Orientation
```

## Listen to change events
```js
movieclip.x.changed.connect(function(newValue, oldValue)
{
  trace("movieclip.x changed! " + newValue);
});
```
This is possible thanks to `Value<Float>`, generics in Haxe are great!

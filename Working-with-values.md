#### Understanding Value wrappers
##### `AnimatedFloat` / `Value<A>` for properties (like x, y, rotation etc..)
`Value<A>` wraps a single value, notifying listeners when the value changes.

Why does `movieclip.x = 10` does not work? Because of AnimatedFloats, which extends `Value<A>`.
Many properties in Flambe are `AnimatedFloat`s. Using `animateTo()` on an `AnimatedFloat` value makes it dead simple to say, spin a sprite or fade out a sound. 
To change the actual value, you should use the underscore.

### Some examples
```js
// Direct set value
movieclip.x._ = 130;

// animate to 10px (absolute) with easing
movieclip.x.animateTo(10, 1, Ease.backInOut); 

// animate += 10px (relative) with easing
movieclip.x.animateBy(10, 1, Ease.backInOut); 

// Edit global volume
System.volume._ = 0.5;

// Get stage width/height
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

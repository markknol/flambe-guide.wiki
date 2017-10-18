<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>

## Understanding Value wrappers

##### `AnimatedFloat` / `Value<A>` for properties (like x, y, rotation etc..)

[Value&lt;A&gt;](https://aduros.com/flambe/api/flambe/util/Value.html) wraps a single value, notifying listeners when the value changes. 

Why does `sprite.x = 10` does not work? Because of [AnimatedFloat](https://aduros.com/flambe/api/flambe/animation/AnimatedFloat.html)s, which extends `Value<A>`.
Many properties in Flambe are AnimatedFloats. Using [animateTo](https://aduros.com/flambe/api/flambe/animation/AnimatedFloat.html#animateTo)-function on an AnimatedFloat value makes it dead simple to say, spin a sprite or fade out a sound. 

:thought_balloon: Note: _To change the actual value, you should use the underscore._

### Some examples
```haxe
// Direct set value
sprite.x._ = 130;

// animate to 130px (absolute) with easing
sprite.x.animateTo(130, 1, Ease.backInOut); 

// animate += 10px (relative) with easing
sprite.x.animateBy(10, 1, Ease.backInOut); 

// coin flip animation
// scales 20 times from 1 to -1 at 0.8 seconds per flip
sprite.scaleX.behavior = new Sine(1, -1, 0.8, 20); 

// shake animation
sprite.x.behavior = new Jitter(sprite.x._, 20); 
sprite.y.behavior = new Jitter(sprite.y._, 20); 

// Edit global volume
System.volume._ = 0.5;

```
### Value wrappers for several types
```haxe
System.hidden._ // Bool
System.stage.orientation._ // Orientation
```

## Listen to change events
```haxe
sprite.x.changed.connect(function(to, from)
{
  trace('sprite x-pos changed from $from to $to');
});
```
### Easings
Flambe supports a lot of common [easing functions](https://aduros.com/flambe/api/flambe/animation/Ease.html). An easy cheatsheet for choosing the right easing can be found here http://easings.net/en

### Animation and timing

The classes in the [flambe.script](https://aduros.com/flambe/api/flambe/script/)-package provide a way to compose complex animations. The [Script](https://aduros.com/flambe/api/flambe/script/Script.html) component can
be added to an Entity to give it some scripted behavior.

```haxe
    var script = new Script();

    // First spin a sprite, and then fade out a sound
    script.run(new Sequence([
        new AnimateTo(someSprite.rotation, 360, 1),
        new AnimateTo(somePlayback.volume, 0, 1),
    ]));

    // Call a function every two seconds
    script.run(new Repeat(new Sequence([
        new CallFunction(function () {
            trace("Tick");
        }),
        new Delay(2),
    ])));

    entity.add(script);
```
> More on composable animations can be found in <a href="http://blog.stroep.nl/2013/10/tweening-with-flambe/">this blogpost</a>.
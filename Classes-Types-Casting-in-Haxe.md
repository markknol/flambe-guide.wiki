<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>For more info you should check out <a>http://haxe.org/doc/cross/reflect</a> but as a quick reference this could be useful. 

### Type check
```haxe
Std.is(myInstance, Sprite);
```
### toString anything
```haxe
Std.string(myThing);
```

### Check if NaN
```haxe
Math.isNaN(15);
```

### Get type of class
```haxe
Type.getClassName(Type.getClass(str));
```

### hasOwnProperty
```haxe
Reflect.hasField(myInstance, "x");
```
### Casting
```haxe
// explicit resolve type
var poolable:IPoolable = cast(child, IPoolable);

// auto resolve type
var poolable:IPoolable = cast child;
```
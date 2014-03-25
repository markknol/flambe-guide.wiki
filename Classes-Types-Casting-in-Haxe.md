<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>For more info you should check out <a>http://haxe.org/doc/cross/reflect</a> but as a quick reference this could be useful. 

### Define (public) class variable with specific type
```js
public var myClassInstance:MyClass;

// .. later in your code, instantiate it:
myClassInstance = new MyClass();
```

### Type check
```js
Std.is(myInstance, Sprite);
```

### Get type of class
```js
Type.getClassName(Type.getClass(str));
```

### hasOwnProperty
```js
Reflect.hasField(myInstance, "x");
```

### Casting
```js
// explicit resolve type
var poolable:IPoolable = cast(child, IPoolable);

// auto resolve type
var poolable:IPoolable = cast child;
```
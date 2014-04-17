<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>For more info you should check out <a>http://haxe.org</a>, <a href="http://api.haxe.org/">API docs</a> and <a href="http://github.com/Simn/HaxeManual/blob/master/HaxeDoc.pdf?raw=true">Haxe manual</a> but as a quick reference this could be useful. 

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
# Language comparison cheatsheet
<table width="100%" style="width:100%">
<tr><td colspan=4>Basic types</td></tr>
<tr>
<td>
<h4>Haxe</h4>
<pre>
Bool
String
Int
Float
Dynamic
Void
Array&lt;Dynamic>
Array&lt;String>
</pre>
</td>
<td>
<h4>Javascript</h4>
<pre>
Boolean
String
Number
Number
Object

Array
Array
</pre>
</td>
<td>
<h4>AS3</h4>
<pre>
Boolean
String
int
Number
Object
void
Array
Vector.&lt;String>
</td>
<td>
<h4>TypeScript</h4>
<pre>
boolean 
string
int
number 
any
void 
any[]
string[]
</pre>
</td>
</tr>
</table>
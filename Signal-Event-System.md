Flambe does not know the concept of event listeners but uses an own implementation of signals. You can 'connect' signals yourself, but these are not automatically disposed.
Therefore you should always add a `Disposer` instance to the owner of the `Component` class, and connect the signals via the `Disposer`. You only have to know how much parameters are given to the callback function, and choose `connect0`, `connect1` or `connect2` functions. When the `Disposer` is disposed, the signal-connections are released (removed) too.
If you want to remove signals manually, the `connect` functions return an `SignalConnection`, which is disposable.
### Listen to stage resize
<strong>Manually connect and dispose</strong>
```js

var resizeConnection:SignalConnection = System.stage.resize.connect(onResize);
// .. later in your class
resizeConnection.dispose();

```
<strong>Using a Disposer instance</strong>
```js

_disposer.connect0(System.stage.resize, onResize);

private function onResize():Void
{
	
}

```
.. make sure your `Disposer` instance is added to an `Entity`, otherwise you have to call its `dispose()` yourself.

### Full example; Create auto removing listeners / signal connections
```js
private var _disposer:Disposer;
	
override public function onAdded():Void 
{
	super.onAdded();
	
	// add Disposer instance to owner (Entity) 
	owner.add(_disposer = new Disposer());
	
	// connect using Disposer, instead of 'System.pointer.down.connect(onPointerDown)'
	_disposer.connect1(mySprite.pointerDown, onPointerDown);
	_disposer.connect1(mySprite.pointerUp, onPointerUp);
}

private function onPointerDown(event:PointerEvent):Void { 
	trace('mouse+touch down');
}
private function onPointerUp(event:PointerEvent):Void { 
	trace('mouse+touch up');
}

override public function dispose():Void
{	
	// No need to remove the Disposer instance, since all components are removed by default on dispose
	// No need to remove signal connections. The Disposer automatically removes connections
	super.dispose();
}

```
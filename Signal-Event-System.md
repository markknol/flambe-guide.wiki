<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>Flambe does not know the concept of events but uses an own implementation of signals.
### Listening to signals
You can listen to a signal using the `connect`-function.  
<strong>Listen to stage resize signal</strong>
```js
// System.stage.resize is a Signal, listen to it.
System.stage.resize.connect(onResize);

private function onResize()
{
   trace('stage has just resized!');
}
```
### Create own signal
```js
// create signal (which dispatches one string).
public var messageSignal:Signal1<String> = new Signal1<String>(); 

// add listener
messageSignal.connect(onMessage);
private function onMessage(value:String)
{
   trace(value); 
}

// dispatch
signal.emit("hello"); 
```
## One-shot connections
Tells the connection to dispose itself after being used once.
```
signal.connect(function() {...}).once();
```
## Dispose signals
You can 'connect' signals yourself, but these are not automatically disposed from your current context.
If you want to remove signals manually, the `connect` function returns a [SignalConnection](https://aduros.com/flambe/api/flambe/util/SignalConnection.html), which is disposable.
Another option is to add a [Disposer](https://aduros.com/flambe/api/flambe/Disposer.html) component to your Entity, and connect the signals via the Disposer. You only have to know how much parameters are given to the callback function, and choose `connect0`, `connect1` or `connect2` functions (based on amount of arguments). When the `Disposer` is disposed, the signal-connections are released (removed).

<strong>Using a Disposer instance</strong>
```js

_disposer.connect0(System.stage.resize, onResize); // resize callback function has no arguments, use 'connect0'

private function onResize():Void
{
	trace("Resize");
}

```
.. Since `Disposer` is a Component, you can choose to add it to your `Entity`, otherwise you have to call `_disposer.dispose()` to remove registered connections manually/

### Full example; Create auto removing listeners / signal connections
Some notes on following example; No need to remove the Disposer instance anywhere, since all components are disposed when an entity is disposed. The Disposer automatically removes connections, so no need to remove signal connections anywhere manually.
```js
private var _disposer:Disposer;
	
override public function onAdded():Void 
{
	super.onAdded();
	
        _disposer = owner.get(Disposer); // grab disposer out of entity
	if (disposer== null) owner.add(_disposer = new Disposer()); // .. or add one when there is none
	
	// connect using Disposer, instead of 'System.pointer.down.connect(onPointerDown)'
	_disposer.connect1(mySprite.pointerDown, onPointerDown); // callback has 1 arguments, use 'connect1'
	_disposer.connect1(mySprite.pointerUp, onPointerUp);
}

private function onPointerDown(event:PointerEvent):Void { 
	trace('pointer down');
}
private function onPointerUp(event:PointerEvent):Void { 
	trace('pointer  up');
}

```
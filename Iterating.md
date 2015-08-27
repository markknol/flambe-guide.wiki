To iterate over the hierarchy, use the `parent`, `firstChild`, `next` and `firstComponent` fields. 

### Loop through components
```haxe
var component = entity.firstComponent;
while (child != null) 
{
	var next = component.next; 
	
	// do something with child here
	doSomethingWith(component);
	
	component = next;
}
```
### Loop through child entities
```haxe
var child = entity.firstChild;
while (child != null) 
{
	var next = child.next; 
	
	// do something with child here
	doSomethingWith(child);
	
	child = next;
}
```

> As you may noticed, Flambe uses a linked-list to define the hierarchy.
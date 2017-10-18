<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>

## Putting entities in entities

This is a example to illustrate how to nest two Entities with sprites. 

```haxe
var myEntity = new Entity()
	.add(new FillSprite(0x154d79, 100, 100)); // blue square

var myNestedEntity = new Entity()
	.add(new FillSprite(0xefbf74, 40, 40)); // orange square

System.root.addChild(myEntity);
myEntity.addChild(myNestedEntity);
```
This can be written shorter:
```js
System.root.addChild(new Entity()
	.add(new FillSprite(0x154d79, 100, 100))
	.addChild(new Entity()
		.add(new FillSprite(0xefbf74, 40, 40)))
);
```
If you would rotate the Sprite of the container Entity then the content of the nested entity rotates along.

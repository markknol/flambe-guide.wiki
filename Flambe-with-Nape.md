<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
### Physics engine that works with Flambe
_Nape is a powerful, fast, and friendly 2D Rigid Body physics engine for AS3/Haxe. Nape is open-source and free to use for personal and commercial projects._   

![nape](https://f.cloud.github.com/assets/576184/668637/7ecfb56a-d81b-11e2-8716-16de904a8db1.jpg)

With Flambe, you can use all _none-rendering_ related features of Haxe NAPE.  

### Installation
Install from commandline: `haxelib install nape`  

In your _flambe.yaml_, add a haxelib to your project by changing the haxe_flags line: 

     haxe_flags: -lib nape -D NAPE_RELEASE_BUILD 

(`-D NAPE_RELEASE_BUILD` enables aggressive optimization in Nape, though 
you may want to remove it for debugging) 

To get Nape showing up in code completion, you'll have to include it in 
the project (as classpath) of the IDE you're using. 

### Debugging view
To see the debug view of Nape, you should test using the Flash target. 

You can add this component to your game:  
https://gist.github.com/markknol/6932447

You can use it like this:  
`System.root.add(new NapeDebugView());`

### Links 
 * <a href="https://github.com/aduros/flambe-demos/tree/master/physics">Demo Flambe project</a>   
 * <a href="http://napephys.com/">NAPE website</a>  
 * <a href="http://www.codeandweb.com/physicseditor/start-download">NAPE editor</a> 
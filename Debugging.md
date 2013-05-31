### Breakpoints
In FlashDevelop you can add breakpoints by clicking on the left side of a linenumber in the editor and choose 'test project' (blue play-button in top bar).  

### Writing messages to the console 
You can use `trace()`. 

For HTML-target, this is send to the console.log of your browser 
For Flash-target inside flashdevelop's output window.

Debug messages only appear in a debug build. 
More info: <a>http://haxe.org/doc/cross/trace</a>
#### Conditional compilation
For debug purposes it could be very useful to use [[debug conditional compilation tags|Conditional-compilation#debug]].
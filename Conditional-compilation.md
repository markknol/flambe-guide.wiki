Sometimes you need two builds to be slightly different. The quick and dirty way is to use the compiler preprocessor: `#if flambe_air foo() #else bar() #end` will compile to foo() in AIR, and bar() in Flash and HTML5.
### Syntax
```
#if flambe_air 
   foo();
#elseif flash
   fuu();
#else 
   bar();
#end
```

### Possible options
Might not be complete.
```
flash
html
debug
flambe_air 
```

### Debug 
If you are using FlashDevelop, in the top of the bar there is a 'debug/release' dropdown. This option affects the debug setting. So you can use this wisely to automatically hide debug information.
```
#if debug
   private var _debug:Bool = true;
#else
   private var _debug:Bool = false;
#end
```
> More debugging topics can be found here: [[Debugging]].
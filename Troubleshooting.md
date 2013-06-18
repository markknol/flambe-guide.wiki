### Never work locally `file://`
HTML version breaks when you work offline use images, the browser requires file parsing, which will throw a security error if loaded from `file://`. To properly test, you should load from a real web server. One way to do this is `python -m SimpleHTTPServer` then navigating to `localhost:8000/index.html`.

### Mobile performance problems with big images
Due HTML target, images should NEVER be larger than 1024x1024. Yes, it compiles, yes it runs, but makes mobile performance very slow with random crashes... No fun. Also double-check Flump's settings to limit to 1024 if you target HTML.

### Compiler errors 
**Build halted with errors?**

     'NoneType' object has no attribute 'ant_glob'
You probably have an invalid source folder defined. Usually happens when deleting source folders from outside of Flash Develop.

     AttributeError: 'str' object has no attribute 'name'
For some reason when you compile in 'release'-mode, you get this error randomly. Try compiling again (and again), or use the 'debug' version. This is a [known bug](https://github.com/aduros/flambe/issues/67) in the build script.

     'FileNotFoundError: [Errno 2] No such file or directory: 'C:\\Projects\\MyGame\\..\\bin\\waf'
You probably have an invalid path to the Flambe source folder. If you used `flambe dev`, double check the source path (should be `haxelib dev flambe "PATH_TO\flambe_source\src"` (don't forget the _src_ in the path). 
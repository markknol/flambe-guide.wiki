### Never work locally (file:// .. )
HTML version breaks with images when working offline, due browser sandbox: use webserver or map local using <a href="http://www.charlesproxy.com/download/">Charles Proxy</a>

### Mobile performance problems with big images
Due HTML target, images should NEVER be larger than 1024x1024. Yes, it compiles, yes it runs, but makes mobile sloooowww + acting weird + crashes and stuff... No fun. Also double-check Flump's settings to limit to 1024.

### Compiler errors
    'NoneType' object has no attribute 'ant_glob'
You probably have an invalid source folder defined. Usually happens when deleting source folders from outside of Flash Develop.


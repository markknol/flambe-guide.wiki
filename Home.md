This unofficial guide for [Flambe](https://github.com/aduros/flambe).

### Installation
<table width="100%">
<tr>
<td valign=top>
<h3>1. Basic Haxe needs</h3>
<h4>Install these programs:</h4>
<table width="100%">
<tr>
<td valign=top>
<a href="http://www.flashdevelop.org/"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/8/87/FlashDevelop_4_Logo.png/100px-FlashDevelop_4_Logo.png" align="left"  height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://www.flashdevelop.org/>FlashDevelop</a></td><td valign=top>
<a href="http://haxe.org/download"><img src="http://www.davidarno.org/wp-content/uploads/2011/11/haxe.png" align="left" height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://haxe.org/download>Haxe</a>&nbsp;&nbsp;&nbsp;<small><br>(admin should install)</small></td><td valign=top>
<a href="http://www.python.org/download/releases/3.3.0/"><img src="http://www.startwebdevelopment.com/wp-content/uploads/2013/04/python-logo.png" align="left"  height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://www.python.org/download/releases/3.3.0/>Python</a>
</td></tr></table>

(restart computer after install, then GOTO step 2)
</td>
</tr>
<tr>
<td valign=top>
<img src="https://raw.github.com/aduros/flambe/master/tools/embedder/logo.png" align="right"/>
<h3>2. Install Flambe: </h3>

<h4>Open commandline / powershell:</h4>
```js
haxelib install flambe
haxelib run flambe setup

```
</td>
</tr>
<tr>
<td valign=top>
<h4>Flambe in custom folder</h4>
If both command lines runned successfully, <br>you could choose to use Flambe source from a custom folder using this command. 
```js
haxelib dev flambe "PATH_TO\flambe_source\src"
```
FlashDevelop users tip: if you have the flambe installation in your project, use this pre-build command in your project settings:
```js
haxelib dev flambe "$(ProjectDir)/flambe_source/src"
```
</td>
</tr></table>
For optimal fun, install/try all [[External stuff]].  
Trouble with installation? Check [[Troubleshooting]].

## Official flambe resources

Project & sourcecode: <a>https://github.com/aduros/flambe</a><br>
Official Wiki: <a>https://github.com/aduros/flambe/wiki</a><br>
Flambe forum : <a>https://groups.google.com/forum/#!forum/flambe</a><br>
Flambe demos: <a>https://github.com/aduros/flambe-demos/</a><br>
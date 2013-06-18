<img src="https://raw.github.com/aduros/flambe/master/tools/embedder/logo.png" align="right"/>**Unofficial documentation guide for [Flambe](https://github.com/aduros/flambe).**
<h3><small><strong>STEP 1</strong></small> Program installation</h3>
<table width="100%">
<tr>
<td>
<a href="http://www.flashdevelop.org/"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/8/87/FlashDevelop_4_Logo.png/100px-FlashDevelop_4_Logo.png" align="left"  height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://www.flashdevelop.org/>FlashDevelop</a></td><td>
<a href="http://haxe.org/download"><img src="http://www.davidarno.org/wp-content/uploads/2011/11/haxe.png" align="left" height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://haxe.org/download>Haxe</a> (use 3.0)
</td>
<td>
<a href="http://www.python.org/download/releases/3.3.0/"><img src="http://www.startwebdevelopment.com/wp-content/uploads/2013/04/python-logo.png" align="left"  height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://www.python.org/download/releases/3.3.0/>Python</a></td></tr>
<tr>
<td colspan="3">
<small>Restart computer after installation, continue to step 2.</small>
</td>
</tr>
</table>
<h3><small><strong>STEP 2</strong></small> Flambe installation and setup</h3>
<table width="100%">
<tr>
<td>
<strong>Open commandline</strong>
```js
haxelib install flambe
haxelib run flambe setup
```
<small>If you have FlashDevelop installed, the setup will ask to install a FlashDevelop project template for Flambe. This is highly recommended! <br>On Mac and Linux, haxelib run must be run as root (sudo).</small>
</td>
</tr>
<tr>
<td>
<small>Thats it! You can use Flambe now!</small>
</td>
</tr>
</table>
<h3><small><strong>STEP 3</strong></small> Create a project</h3>
Onwards! At this point, you can create a new project by running `haxelib run flambe new`
(or from within FlashDevelop if you installed the template). Projects can be
built from within FlashDevelop, or by running `wafl configure --debug` once,
then `wafl install`. [[Wafl]] is Flambe's build tool.

Then open a browser to _deploy/web/index.html_. The Flash or HTML5 build will run
depending on what your browser best supports. Note that to [[debug|Debugging]] from within
FlashDevelop, your browser needs the Flash [debug player].

Compiling and hacking the [demos] is a great way to learn by example. 

_NOTE: Some of the demos require file parsing, which will throw a security error
if loaded from file://. To properly test, you should load from a real web
server. One way to do this is `python -m SimpleHTTPServer` then navigating
to `localhost:8000/index.html`._

---

* For optimal fun, install/try all [[External stuff]].  
* Want Flambe next to your project? [[Flambe in custom folder]].  
* Trouble with installation? Check [[Troubleshooting]].

## Official Flambe resources

Project & source code: <a>https://github.com/aduros/flambe</a>  
**More Flambe:** <a href="https://github.com/aduros/flambe/wiki"> Official Wiki</a> | 
<a href="https://groups.google.com/forum/#!forum/flambe">Flambe forum</a> |
<a href="https://github.com/aduros/flambe-demos/">Flambe demo projects</a> |
<a href="https://github.com/aduros/flambe/wiki/Changes">Changelist</a><br>


[Haxe]: http://haxe.org/download
[Python]: http://python.org/download
[debug player]: http://www.adobe.com/support/flashplayer/downloads.html
[demos]: https://github.com/aduros/flambe-demos
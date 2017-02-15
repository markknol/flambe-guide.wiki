<img src="http://help.stroep.nl/flambe/flambe.png" align="right"/>**Useful guide for [Flambe](https://github.com/aduros/flambe).**
> Flambe is a Haxe powered 2D game engine that makes cross-platform development actually fun. Spend less time dealing with platform-specific bugs, and more time building great games.

## Installation
<h3>:small_orange_diamond: STEP 1: Program installation</h3><table width="100%">
<tr><td>
<a href="http://haxe.org/download"><img src="https://cloud.githubusercontent.com/assets/576184/3142589/5e2c41a0-e9c9-11e3-9608-75ec07df40e7.png" align="left" height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://haxe.org/download>Haxe 3</a>
</td>
<td>
<a href="http://nodejs.org/"><img src="https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcQn-u8jZzLrFVj3aB0k2YJr5qIux3N0GnH0kqHfU2slfskf1p-Isw" align="left"  height="30"/></a>&nbsp;&nbsp;&nbsp;<a href=http://nodejs.org/>NodeJS</a> 0.8 or higher</td></tr>
<tr>
<td colspan="2">
<small>Restart computer after installation, continue to step 2.</small>
</td>
</tr>
</table>
<h3>:small_orange_diamond: STEP 2: Flambe installation and setup</h3>
<table width="100%">
<tr>
<td>
<strong>Download and setup Flambe by running:</strong> <br>
<pre>npm install -g flambe
flambe update</pre>
<small>On windows use <i>powershell</i> to run the commandlines. On Mac and Linux, you'll need to run both these commands as root using <i>sudo</i>. Also remember to pass the -g flag to npm install.</small>
</td>
</tr>
<tr>
<td>
<small>Thats it! You can use Flambe now!</small>
</td>
</tr>
</table>

*Having troubles installing Flambe with Haxe 3.2 or higher?* Install the latest git version of Flambe: 
<pre>haxelib git flambe https://github.com/aduros/flambe.git</pre>
(Check out [this forumpost](https://groups.google.com/d/msg/flambe/ep3aDOR7CIA/JKHlA8uQPaoJ) for more info about that)


<h3>:small_orange_diamond: <small><strong>STEP 3</strong></small> Create, build and run!</h3>
<table><tr>
<td valign="top">
<strong>:small_blue_diamond: Create a new project</strong>  
<pre>flambe new &lt;directory></pre> A new flambe project will be created in this folder.
<td valign="top">
<strong>:small_blue_diamond: Build the project</strong>  
<pre>flambe build --debug</pre>
You can use <em>html, flash, android, ios, firefox</em> as build-target. Default value is grabbed from [[flambe.yaml file|yaml file]].
<tr><td valign="top">
<strong>:small_blue_diamond: Activate the project</strong>  
<pre>flambe serve</pre> to start a local webserver, and open <a href="http://localhost:7000" target="_blank">http://localhost:7000</a> in your web browser. The Flash or
HTML5 build will run depending on what your browser best supports. The webserver also provides [[Live asset reloading]].
<td valign="top">
<strong>:small_blue_diamond: Run the project</strong>  
<pre>flambe run --debug</pre>
After making a change, you can use this command to rebuild and refresh your web browser in a single step.
For iOS and Android, you need the <a href=http://www.adobe.com/devnet/air/air-sdk-download.html>AIR SDK</a> installed.
</table>
>  * Get the most out of your app [[Using Native Extensions]]
>  * Read this info to [[Setup for iOS]]

#### :golf: Ready to release?
When you're ready to distribute your game, do a release build by omitting the
`--debug` param. Release builds are smaller and faster, but are slower to build
and harder to debug.

## Demo projects
Compiling and hacking the [demos] is a great way to learn by example. 

For help on how to perform some common tasks, see other pages in this wiki.

---

* Want Flambe next to your project? [[Flambe in custom folder]].  
* Trouble with installation? Check [[Troubleshooting]].

[Haxe]: http://haxe.org/download
[debug player]: http://www.adobe.com/support/flashplayer/downloads.html
[demos]: https://github.com/aduros/flambe-demos
[NodeJS]: http://nodejs.org
[debug player]: http://www.adobe.com/support/flashplayer/downloads.html
[demos]: https://github.com/aduros/flambe-demos
[AIR SDK]: http://www.adobe.com/devnet/air/air-sdk-download.html
[Source Maps]: https://developers.google.com/chrome-developer-tools/docs/javascript-debugging
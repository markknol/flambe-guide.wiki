<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
### Handy buttons for FlashDevelop toolbar

If you dislike starting the Flambe server from commandline, try these handy buttons. Copy/paste *Settings/toolbar.xml* from your FlashDevelop folder to your FlashDevelop *'user config files' /settings/* folder. Then add this at end of file, before the `</toolbar>` node, and restart FD:

    <separator />
	<button label="Flambe serve" click="RunProcess" tag="c:\windows\system32\cmd.exe;/c cd $(ProjectDir) &amp; flambe serve &amp; PAUSE" image="490" />
	<button label="Flambe build flash html" click="RunProcess" tag="c:\windows\system32\cmd.exe;/c cd $(ProjectDir) &amp; flambe build flash html" image="491" />

![flashdevelop-icons](https://f.cloud.github.com/assets/576184/1463654/df8e3ed2-4533-11e3-838f-02f000b3cbe4.png)

The first icon will open a console that starts the local Flambe server, the second button compiles both Flash+HTML version (without running it). In the default FlashDevelop template provided by Flambe, only one target is compiled at a time (provided in the _flambe.yaml_ file), so you would use this toolbar button only when you want to deploy both versions your game (in release mode).

**Download**  
If you don't have a custom toolbar, then you could download this [toolbar.xml](http://projects.stroep.nl/flashdevelop/Flambe - Toolbar Buttons.fdz) installer.

### Snippet/Macro
When use a lot of Components, this snippet could be useful:   

![FlashDevelop Macro Snippet](http://projects.stroep.nl/flashdevelop/snippet-macro.gif)
##### Installation Part 1: Create a new snippet
Top menu : Tool > Code Snippets  
Name it "component" 
```
var $(EntryPoint)$(CurWord)$(ExitPoint):$(CurWord) = owner.get($(CurWord));
```
##### Installation Part 2: Create a new macro
Top menu : _Macros_ > _Edit Macros_ > _Add_
 - _AutoRun:_ `False`
 - _Image:_ `67`
 - _Label:_ `Flambe - Get Component`
 - _Shortcut:_ `Ctrl+Alt+Shift+1`
 - _Entries:_
```
InsertSnippet|component
ScintillaCommand|CharRightExtend
ScintillaCommand|LowerCase
ScintillaCommand|LineEnd
ScintillaCommand|NewLine
```


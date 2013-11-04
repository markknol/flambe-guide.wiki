### Handy serve+build buttons in FlashDevelop toolbar

If you dislike building and starting flambe from commandline, try these handy buttons. Copy/paste *Settings/toolbar.xml* from your FlashDevelop folder to your FlashDevelop *'user config files' /settings/* folder. Then add this at end of file, before the `</toolbar>` node, and restart FD:

    <separator />
	<button label="Flambe serve" click="RunProcess" tag="c:\windows\system32\cmd.exe;/c cd $(ProjectDir) &amp; flambe serve &amp; PAUSE" image="490" />
	<button label="Flambe build flash html" click="RunProcess" tag="c:\windows\system32\cmd.exe;/c cd $(ProjectDir) &amp; flambe build flash html" image="491" />

![flashdevelop-icons](https://f.cloud.github.com/assets/576184/1463654/df8e3ed2-4533-11e3-838f-02f000b3cbe4.png)

The first icon will open a console that starts the local Flambe server, the second button compiles both Flash+HTML version (without running it). In the default FlashDevelop template provided by Flambe, only one target is compiled at a time (provided in the _flambe.yaml_ file), so you would use this toolbar button only when you want to deploy both versions your game.
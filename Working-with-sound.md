<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>

### :loudspeaker: Play a sound

To play a cross-platform [Sound](https://aduros.com/flambe/api/flambe/sound/Sound.html), you need to save/encode your sound to different extensions (like this: _mySound.m4a, mySound.mp3, mySound.ogg_). When grabbing the sound out of the [AssetPack](https://aduros.com/flambe/api/flambe/asset/AssetPack.html#getSound), you don't need to add the extension, Flambe will use the right sound for the right platform. For example, Flambe will try to load the MP3 if the environment supports it, otherwise (such as in Firefox) the OGG will be loaded. 

:warning: **Important note:** _Read this if you want to use MP3 in your game https://www.scirra.com/blog/64/why-you-shouldnt-use-mp3-in-your-html5-games_

More on loading (external) assets, read [[Working with assets]].  
Once you have the asset pack, this will play the sound.
```js
pack.getSound("mySound").play();
```
> **Tip:** Convert sounds using [Audacity](http://audacity.sourceforge.net/download/windows?lang=en)  
> Make sure you've also installed [LAME MP3 encoder](http://manual.audacityteam.org/o/man/faq_installation_and_plug_ins.html#lame) and the [FFmpeg import/export library](http://manual.audacityteam.org/index.php?title=FAQ:Installation_and_Plug-Ins#installffmpeg).

## Controlling playback
The `play()` and `loop()` of a [Sound](https://aduros.com/flambe/api/flambe/sound/Sound.html) instance returns a [Playback](https://aduros.com/flambe/api/flambe/sound/Playback.html) instance. You can use the Playback object to manipulate the volume, get the duration or pause/stop the sound. 
```js
var myPlayback:PlayBack = pack.getSound("mySound").play(); // play a sound
```
```js
var myPlayback:PlayBack = pack.getSound("mySound").loop(); // loop a sound
```
### Alter sample volume
Volume values are from 0-1. 
```js
// directly set volume when you start the sound to half volume (0.5)
pack.getSound("mySound").play(0.5);
// .. or set the volume afterwards
myPlayback.volume._ = 0.5; // set volume to half volume
// .. or fade the sound in one second to half volume
myPlayback.volume.animateTo(0.5, 1); 
```
> To understand the animate and underscore syntax, read [[Working with values]].

### Pause/play/stop
Calling `dispose()` on it will stop the sound prematurely.
```js
myPlayback.paused = true; // set to pause
myPlayback.dispose(); // stop sound and remove
```

### Detect when sound completed
```js
myPlayback.complete.connect(onSoundCompleted);
function onSoundCompleted(to:Bool, from:Bool)
{
   trace("onSoundCompleted. " + to);
}
```
> [[More on signals over here|Signal-Event-System]]

## Controlling global volume
If you want to alter the global volume which affects all samples, or want to mute all sounds, you should do that using the [System.volume](https://aduros.com/flambe/api/flambe/System.html#volume) value.
```js
System.volume._ = 0; // mute all sounds
System.volume._ = 1; // unmute
System.volume.animateTo(0.5, 1); // fade global volume to half volume (0.5) in 1 second.
```
## Loading external sounds
You have to add all formats to your manifest. Because there are multiple assets with the same name, Flambe will pick the best one when loading. If your file names don't end in _.ogg_, _.m4a_ or _.mp3_, pass an explicit `AssetFormat` to add().
```
var manifest = new Manifest();
manifest.add("mysound", "mysound.ogg");
manifest.add("mysound", "mysound.m4a");
manifest.add("mysound", "mysound.mp3");

System.loadAssetPack(manifest).get(function (pack) {
     pack.getSound("mysound"); // either came from the ogg, m4a or mp3 depending on browser support
}); 
```
## Support
* You need to test where sound is actually playing. If it works in Flash, does not automatically mean it works in the HTML version. It varies in mobile browsers. Your as good as safe when you encode to all given extensions, then it's up to the browser to support playing that sounds.
* Not all Android devices seems to play sound. On slow/older Android devices sound seem too laggy or don't play instantly which could cause timing issues.
* Some devices are [blacklisted](https://github.com/aduros/flambe/blob/master/src/flambe/platform/html/HtmlAssetPackLoader.hx#L297) for playing sound. You'll get a warning in your console _"HTML5 audio is blacklisted for this browser"._ Use `-D flambe_html_audio_fix` to disable this blacklist and be adventurous.
* On iOS 5+ sound require user input on pointer down. It is a good idea to capture the first tap in your game and play a silent sample.
* Since iOS 9 sound require user input on pointer up.

> Looking for a demo project with sound? See <https://github.com/aduros/flambe-demos/tree/master/horses>
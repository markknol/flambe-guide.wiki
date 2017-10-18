<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>

#### Displaying a preloader

> Make sure you've read [[Working with assets]].

`System.loadAssetPack` returns a Promise. Its `progressChanged` signal can be listened on to show a
progress bar:

```js
    var loader = System.loadAssetPack(Manifest.fromAssets("bootstrap"));
    loader.progressChanged.connect(function () {
        trace("Download progress: " + (loader.progress/loader.total));
    });
    loader.get(function (pack) {
        // Download complete, use the pack to start the game
    });
```
#### 

#### Demo project
Take a look at [Space Date's
preloader](https://github.com/aduros/space-date/blob/master/src/novella/PreloaderScene.hx) for an
example of a simple progress bar. Many games will want to show images and sound in their preloader.
In this case, create two asset packs, "bootstrap" and "main". "bootstrap" is loaded first and
contains only the assets required to display the preloader, while "main" contains all the rest of
the game's assets.
> To learn all about asset packs, read [[Working with assets]]
Flambe uses a [default page](https://github.com/aduros/flambe/blob/master/tools/embedder/index.html)
to embed the game, if one isn't provided. You can provide one by copying that file to `web/index.html`
in your project directory and customizing it.

The size of the game stage is controlled with CSS. To always make the game a certain size, change
the #content CSS sizing in the default embed page (and remove the media query that goes fullscreen
on small screens).

### Prioritize flash or html

The order of the array matters.
```js
// prioritizes flash over html
flambe.embed(["targets/main-flash.swf", "targets/main-html.js"], "content");

// prioritizes html over flash
flambe.embed(["targets/main-html.js", "targets/main-flash.swf"], "content");

```

### Detect if flambe is embedded

If you want to display a message when you have an old flashplayer version or non supported device.
```js
var isEmbedded = flambe.embed(["targets/main-flash.swf", "targets/main-html.js"], "content");

if (!isEmbedded) alert("Sorry, but your browser or flashplayer is too old!");

```



Flambe uses a [default page](https://github.com/aduros/flambe/blob/master/tools/embedder/index.html)
to embed the game, if one isn't provided. You can provide one by copying that file to `web/index.html`
in your project directory and customizing it.

The size of the game stage is controlled with CSS. To always make the game a certain size, change
the #content CSS sizing in the default embed page (and remove the media query that goes fullscreen
on small screens).

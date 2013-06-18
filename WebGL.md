Flambe's WebGL renderer is out of beta and has been enabled by default. All you need to do is
recompile your project to get better performance with WebGL. Browsers without WebGL will fallback seamlessly to canvas.

There are some minor differences between the canvas and WebGL renderers you should know:

* The canvas renderer snaps to the nearest whole pixel when drawing, for
[performance](http://jsperf.com/drawimage-whole-pixels). The WebGL renderer does not, which means smoother
animation, but sprites positioned on subpixels will be aliased slightly.
* The WebGL renderer doesn't perform mipmapping at the moment, so large images that are scaled down may appear aliased.

If you want to disable the WebGL renderer and always use canvas, pass the flags `-D
flambe_disable_webgl` in your wscript like this:

```
    ctx(features="flambe", platforms="html",
        flags="-D flambe_disable_webgl")
```

(You can even pass `flambe_disable_canvas`, if you want to save a few bytes and you're running in a
controlled environment that you know supports WebGL)

As always, please report any rendering bugs so they can be quickly fixed!

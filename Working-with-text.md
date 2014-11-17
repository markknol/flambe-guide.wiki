<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>Working with text is done using bitmap fonts. For every font family, style or color you need a different font file. 

> See all supported apps that create BMfont formatted font files: [[Font tools|External-stuff#font-tools]]

### Convert font to bitmap font using BMfont tool
In the BMFont-tool, use these settings:
* _File_ → _Font settings_
 * Choose font
 * Choose size 
 * Render from TrueType outline _(if you want smooth fonts)_
* _File_ → _Export settings_
  * Bit depth: 32
  * Preset: black text with alpha
  * Font descriptor: Text
  * Texture: Png
* _File_ → _Save bitmap font as.._ 
  * Put in your Flambe project under `./assets/global/myFontName.fnt` folder

### Use font with code
```js
var font = new Font(pack, "myFontName");
var myTextSprite:TextSprite = new TextSprite(font, "Hello world!");
myTextSprite.align = TextAlign.Left;
owner.addChild(new Entity().add(myTextSprite));

// change the text using .text property:
myTextSprite.text = "Flambe";
``` 
> Tip: To use newlines, use _\n_ in your text.

### Different line height or letter spacing
```js
myTextSprite.letterSpacing._ = 10;
myTextSprite.lineSpacing._ = 50;
```
### Make text wrap on particular width
Default there is no word-wrapping. The `wrapWidth` property sets the maximum available width of this text before word wrapping to a new line. 
```js
myTextSprite.wrapWidth._ = 500;
```
#### In need of a dummy font? 
[Download a bitmap font](http://dump.stroep.nl/BMFont_Arial.zip) (Arial 18px)

### Creative with bitmapfonts
If you add some 'padding' (not 'spacing') in the export options, you can decorate the outputted .png-file in Photoshop with some colors/effects/gradients. For example, Flambe does not natively support filters like a shadows, glows or gradients. You can bake this inside your bitmap.

For the gradients, Its not simple to add them with photoshop, unless you use the "equalize the cell heights" in the export options. Then all chars have the same height and is a bit easier to add the gradients. Of course, the texture will be a bit bigger in that case, since there is a bit more whitespace.

> Looking for a demo project with text? See <https://github.com/aduros/flambe-demos/tree/master/text>
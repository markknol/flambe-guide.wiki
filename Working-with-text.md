Working with text is different, you can only use bitmap fonts, and you should create them yourself. For every font family, style or color you need a different font file. 
### 1. Convert font to bitmap font
You need this tool: <a>http://www.angelcode.com/products/bmfont/</a>
In BMFont, use these settings:
<ul>
<li>_File_ → _Font settings_</li>
	<ul>
	<li>Choose font</li>
	<li>Choose size </li>
	<li>Render from TrueType outline _(if you want smooth fonts)_</li>
	</ul>
<li>_File_ → _Export settings_</li>
	<ul>
	<li>Bit depth: 32</li>
	<li>Preset: black text with alpha</li>
	<li>Font descriptor: Text</li>
	<li>Texture: Png</li>
	</ul>
<li>_Save font as.._ Put in your project under `assets/global/myFontName.fnt` folder</li>
</ul>
### 2. Use font with code
```js
var font = new Font(pack, "myFontName");
var myTextField:TextSprite = new TextSprite(font, "Hello world!");
owner.addChild(new Entity().add(myTextField));

``` 
#### Test font
[Download a bitmap font](http://dump.stroep.nl/BMFont_Arial.zip) (Arial 18px)

If you add padding in the export function, you can decorate the outputted png file in Photoshop with colors/effects/gradients.

### Preparation

* In Flash, every animation (timeline) needs to be a library-symbol with Actionscript _base class_ `flash.display.MovieClip`.
* Every symbol element in the animation, should be have the base class `flash.display.Sprite`. 

> Sprites will end up in the spritesheet/atlas/texture, timelines will be stored in a JSON file. 

### Checklist


- [x] Don't use assets larger than 1024x1024;
- [x] Don't use shape tweens;
- [x] Don't use masks;
- [x] Don't use blendmodes or tinting;
- [x] Keep your assets optimized. If you're using images that are larger than the visible area trim them before importing. You may also use 'break apart' to use segments of a larger image;
- [x] Keep scale of sprites in scale of how you use them;
- [x] Images that are diagonal in shape should be rotated back to 0 or 90 degrees, imported in Flash and then rotated back on the timeline, this will take less texture space;
- [x] An animation cannot end with nested movieclip animation on stage. Flump will stop the main timeline, but keep playing the nested movieclips. So make sure the last frame of an animation is essentially a still image;
- [x] All images should be set to lossless in Flash. Don't use JPEG compression;
- [x] MovieClips used as a 'graphic' on the timeline will be converted back to a MovieClip in Flump. What this means is that you can't rely on using any specific graphic functionality, like playing only once, or using a different start frame number than 1;
- [x] Make sure all used animations/assets are exported as MovieClips or Sprites. Make sure they have _'export in frame 1'_ enabled;
- [x] Keep use of transparent layers to a minimum;

More important, always test these things:

* Test the animations in the flump tool
* Check if the generated texture isn't too large

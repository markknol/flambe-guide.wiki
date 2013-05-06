## Tools
Flambe works very close with Flash IDE in combination with Flump. <br>
Download Flump here: http://threerings.github.io/flump/

## Get nested child of flash movie
<div>
From flump-exported animations, you can grab its children via the layer names. 
```js
movie.getLayer("arm").get(MovieSprite).getLayer("hand").get(MovieSprite);
```
Note: in the latest version, movie is a [[Value&lt;MovieSprite&gt;|https://github.com/markknol/flambe-guide/wiki/Working-with-values]] so you have to use the underscores in between.
```js
movie.getLayer("arm").get(MovieSprite)._.getLayer("hand").get(MovieSprite)._;
```
</div>
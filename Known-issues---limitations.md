<p><strong> - Multiple source folders in flashdevelop</strong>
<s>not possible</s> Possible with this fix in flambe.py <a>https://github.com/aduros/flambe/issues/75</a>

</p>
<p>
- <strong>Limited in blendmodes / filters</strong>
Filters should be flattened down in the assets. You only have NORMAL/ADD blendmode, but on mobile ADD can be heavy (yeah back to 1997)</p>
<p>
<strong>- Responsive design</strong>
Since you probably are going to create a mobile project, the project should be liquid (/responsive/scalable/resizable). There is no fixed size.
</p>
<p>
<strong>- Images size limit</strong>
Due HTML target, images should NEVER be larger than 1024x1024. Yes, it compiles, yes it runs, but makes mobile sloooowww + acting weird + crashes and stuff... No fun. Also double-check Flump's settings to limit to 1024.
<p>
<strong>- Sound</strong>
Does not work on all android browsers. On iOS5, it needs user activation, which is not a buildin feature.
</p>
<p>
<strong>- Random rotation on objects bug (android)</strong>
Objects start to rotate randomly on S2/S3 + some other android devices. Known as the tilt glitch. There is no bugfix. Blame androids native browser. See <a>https://github.com/aduros/flambe/issues/63</a>
</p>

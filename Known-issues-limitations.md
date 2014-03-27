<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
### Limited in blendmodes / filters</strong>
Filters should be flattened down in the assets. You only have NORMAL/ADD blendmode, but on mobile ADD can be heavy (yeah back to 1997)

###  Responsive design
Since you probably are going to create a mobile project, the project should be liquid (/responsive/scalable/resizable). There is no fixed size. Responsive layouts should be created procedurally.

###  Images size limit
Due HTML target, images should NEVER be larger than 1024x1024. Yes, it compiles, yes it runs, but makes mobile sloooowww + acting weird + crashes and stuff... No fun. Also double-check Flump's settings to limit to 1024.

### Sound
Does not work on all android browsers. On iOS, the first sound play must come from a user event handler (like a touch). After that first play, sounds can then be played at any time.

### UI Components
There are no default UI components available for Flambe, so out of the box there are no input textfields/comboboxes/sliders etc.

### WebGL
Most mobile devices don't support WebGL. WebGL has more render power, so the difference can be large  between desktop and mobile. Tip: Test on mobile very often.
<img src="https://raw.github.com/aduros/flambe/master/command/data/scaffold/icons/72x72.png" align="right"/>
## name/description
```
// Basic information about the game.
name: Your Game
description: A short one-line description.
```
## developer
```
// Information about the game developer.
developer:
  name: Your Company Name
  url: http://yourwebsite.com
```
## id
```
// The game's unique identifier.
id: com.yourdomain.yourgame
```
## version
```
// The game's version string.
version: 1.0.0
```
## main
```
// The main class name.
main: urgame.Main
```
## default_platform
```
// The platform to use when invoking `run` or `build` with no arguments.
default_platform: flash
```
## orientation/fullscreen
```
// The initial orientation and fullscreen state on mobile devices.
orientation: portrait
fullscreen: true
```
## haxe_flags
```
// Additional flags to pass to the Haxe compiler.
haxe_flags: -lib nape -D foobar
```
## extra_paths
```
// Additional paths to include in the build.
 extra_paths:
   assets: dir1 dir2
   libs: dir1 dir2
   src: ../dir1 ../dir2
   web: ["dir1 with spaces", "dir2"]
```
## android
```
// Android-specific configuration.
android:
  # https://developer.android.com/guide/topics/manifest/manifest-intro.html
  AndroidManifest.xml: |
    <manifest android:installLocation="auto">
      <uses-permission android:name="android.permission.INTERNET" />
    </manifest>
```
## ios
```
// iOS-specific configuration.
ios:
  # http://developer.apple.com/library/ios/#documentation/general/Reference/InfoPlistKeyReference
  Info.plist: |
    <key>UIDeviceFamily</key>
    <array>
      <string>1</string>
      <string>2</string>
    </array>
    <key>UIPrerenderedIcon</key>
    <true/>
```
## firefox
```
// Firefox App-specific configuration.
firefox:
  # https://developer.mozilla.org/en-US/docs/Web/Apps/Manifest
  manifest.webapp:
    {
      default_locale: "en",
      # type: "privileged",
      # permissions: [...]
    }
```
Sometimes you need two builds to be slightly different. The quick and dirty way is to use the compiler preprocessor: The following example will compile `foo()` in html, and `fuu()` in Flash, and `bar()` in other platforms.
### Syntax
```
#if html
   foo();
#elseif flash
   fuu();
#else 
   bar();
#end
```
### Flambe specific options (flags)
Such flags are simply said, just booleans, which could be provided to the haxe compiler. When provided they are _true_, when not provided, the are _false_. In your _.yaml file_, you can add these flags like this `haxe_flags: -D flambe_disable_webgl`. You can also add own tags this way.
<small>Disclaimer: This list might not be complete.</small>

 * `flash` Activated when compiling using Flash target
 * `js` Activated when compiling using Javascript
 * `html` Activated when compiling Web build
 * `debug` Activated when compiling with -debug
 * `air` Activated when compiling Air build (iOS, Android)
 * `android` Activated when compiling Android
 * `ios` Activated when compiling iOS
 * `firefox` Activated when compiling Firefox build
 * `flambe_air`
 * `flambe_disable_reloading`
 * `flambe_disable_autoresize`
 * `flambe_disable_webgl` Disables webGL when true, HTML only.
 * `flambe_disable_canvas` Disables 2d canvas when true, HTML only.
 * `flambe_html_audio_fix`
 * `flambe_keep_logs`
 * `flambe_debug_text`
 * `flambe_debug_renderer`
 * `flambe_transparent` for transparent canvas backgrounds, HTML only.
 * `flambe_keep_asserts`
 * `flambe_disable_html_retina` to disable canvas DPI scaling.

### Debug 
If you are using FlashDevelop, in the top of the bar there is a 'debug/release' dropdown. This option affects the debug flag. So you can use this wisely to automatically hide debug information.  In release build, the code inside this block does not even exist. 
```
#if debug
   debugOnlyThing();
#end
```
> More debugging topics can be found here: [[Debugging]].

### All haxe specific flags:
Normally you maybe don't need this, but this is a list of all haxe-language specific predefined flags. You can get this list by running this command: `haxe --help-defines`
```plain
absolute-path : Print absoluate file path in trace output
advanced-telemetry : Allow the SWF to be measured with Monocle tool
as3 : Defined when outputing flash9 as3 source code
check-xml-proxy : Check the used fields of the xml proxy
core-api : Defined in the core api context
dce : The current DCE mode
dce-debug : Show DCE log
debug : Activated when compiling with -debug
display : Activated during completion
display-mode : The display mode to use (default, position, metadata, usage)
dll-export : GenCPP experimental linking
dll-import : GenCPP experimental linking
doc-gen : Do not perform any removal/change in order to correctly generate docum
entation
dump : Dump the complete typed AST for internal debugging
dump-dependencies : Dump the classes dependencies
fdb : Enable full flash debug infos for FDB interactive debugging
flash-strict : More strict typing for flash target
flash-use-stage : Keep the SWF library initial stage
format-warning : Print a warning for each formated string, for 2.x compatibility
gencommon-debug : GenCommon internal
haxe-boot : Given the name 'haxe' to the flash boot class instead of a generated name
haxe-ver : The current Haxe version value
interp : The code is compiled to be run with --interp
java-ver : <version:5-7> Sets the Java version to be targeted
js-classic : Dont use a function wrapper and strict mode in JS output
macro : Defined when we compile code in the macro context
macro-times : Display per-macro timing when used with --times
neko-source : Output neko source instead of bytecode
neko-v1 : Keep Neko 1.x compatibility
network-sandbox : Use local network sandbox instead of local file access one
no-compilation : Disable CPP final compilation
no-copt : Disable completion optimization (for debug purposes)
no-inline : Disable inlining
no-macro-cache : Disable macro context caching
no-opt : Disable optimizations
no-pattern-matching : Disable pattern matching
no-root : GenCS internal
no-swf-compress : Disable SWF output compression
no-traces : Disable all trace calls
php-prefix : Compiled with --php-prefix
real-position : Disables haxe source mapping when targetting C#
replace-files : GenCommon internal
scriptable : GenCPP internal
swc : Output a SWC instead of a SWF
swf-compress-level : <level:1-9> Set the amount of compression for the SWF output
swf-debug-password : Set a password for debugging.
swf-direct-blit : Use hardware acceleration to blit graphics
swf-gpu : Use GPU compositing features when drawing graphics
swf-mark : GenSWF8 internal
swf-metadata : =<file> Include contents of <file> as metadata in the swf.
swf-preloader-frame : Insert empty first frame in swf
swf-protected : Compile Haxe private as protected in the SWF instead of public
swf-script-timeout : Maximum ActionScript processing time before script stuck di
alog box displays (in seconds)
sys : Defined for all system platforms
use-nekoc : Use nekoc compiler instead of internal one
use-rtti-doc : Allows access to documentation during compilation
vcproj : GenCPP internal
```
> [More on Compiler Flags on haxe.org](http://haxe.org/manual/tips_and_tricks#compiler-metadata)

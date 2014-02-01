* [[Known compiler bugs]]
* New features
  * Added `#pragma naked`
  * Added `#pragma warning (enable|disable) XXX`
  * Added `#pragma warning (push|pop)`
  * Added `__line` constant
  * Added `#warning` directive (#7)
  * Made it possible to have a trailing comma in array initialiers (#14)
* Other changes
  * Redefined `__Pawn` as `0x030A` (previously was `0x0302`) (#5)
  * Appended `.samp` to the version string for easy identification
  * Removed generation of `_inc_XXX` symbols for included files (automatic include guards) (#6)
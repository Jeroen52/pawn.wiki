Table of contents
-----------------

* [Bug fixes](#bug-fixes)
* [Features](#features)
  * [Preprocessor directives](#preprocessor-directives)
    * [#pragma naked](pragma-naked)
    * [#pragma warning](pragma-warning)
    * [#warning](warning)
  * [Built-in constants](#built-in-constants)
    * [__line](#__line)
  * [Other features](#other-features)
    * [Trailing comma in array initializers](#trailing-comma-in-array-initialiers)
* [Breaking changes](#breaking-changes)
  * [No automatic #include guards](#no-automatic-include-guards)
  * [New __Pawn value](#new-__pawn_value)
* [Other changes](#other-changes)
  * [Version string](#version-string)

Bug fixes
---------

See [[Known compiler bugs]] for the full list of known bugs and their
current status.

Features
--------

### Preprocessor directives

#### #pragma naked

Suppress the "must return a value" warning for a function.

This can be used on functions that don't have a return statement but still return
a value, e.g. via `#emit retn`.

#### #pragma warning

This directive comes in two forms:

  * `#pragma warning (enable|disable) XXX`

  Enable or disable a warning by its number.

  Useful for hiding unwanted warnigns that otherwise cannot be fixed.

  * `#pragma warning (push|pop)`

  Save or restore the list of currently disabled warnings.

  This can be used in conjuction with the previous form to toggle warnings
  for a piece of code:

  ```c++
  #pragma warning push
  #pragma warning disable XXX

  // some code here
  ...
  
  #pragma warning pop
  ```

#### #warning

Print a custom warning.

This works similar to the `#error` directive. For example, compiling a file
that contains

```c++
#pragma warning Don't include this file
```

would result in

```
warning 237: user warning: Don't include this file
```

### Built-in constants

#### __line

Holds the current line number.

### Other features

#### Trailing comma in array initialiers

It is now allowed to have a final trailing comma in array initializer lists:

```c++
new a[][] = {
    {1, 2},
    {3, 4}, // no error
};
```

Breaking changes
----------------

The following changes can break existing code (use -Z to disable them):

### No automatic #include guards

The automatic generation of `_inc_XXX` symbols was disabled due to their
inconsistent behavior across platforms. See [#6](../issues/6) for details.

Now in order to be able to include the same file multiple times (without
getting multiple symbol definition errors at compile time), you can add
the following lines at the top of the include file:

```c++
#if defined name_of_include
  #endinput
#endif
#define name_of_include

// rest of code goes here
```

### New __Pawn value

The value of the built-in `__Pawn` constant has been changed from `0x0302` to
`0x030A` ([#5](../issues/5)). This can be used to detect this compiler at
compile time and possibly emit different code, for example:

```c++
#if __Pawn == 0x030A
  // code here
#else
  // alternate code
#endif
```

Other changes
-------------

### Version string

The compiler version string that can be seen in compile output and in file
properteis on Windows now ends with `.samp`. This helps distinguish it from
the official compiler.

elf-tools
=========

This is a collection of command-line tools for viewing and editing file formats
used in elf/Silky's games.

Changes in this fork
--------------------

Fork of [nunuhara/elf-tools](https://github.com/nunuhara/elf-tools). Its
`libai5` submodule points to [libai5-ds](https://github.com/DrSimp515/libai5-ds)
(which uses [nulib-ds](https://github.com/DrSimp515/nulib-ds)); the upstream versions
cannot build these changes, so clone with `--recurse-submodules`:

    git clone --recurse-submodules https://github.com/DrSimp515/elf-tools-ds

* **`--latin`** for `elf mes compile` and `elf mes decompile`: enables the
  single-byte Latin encoding (see the
  [nulib-ds README](https://github.com/DrSimp515/nulib-ds#changes-in-this-fork)).
  Use the same option when compiling and decompiling, and run the game engine
  ([ai5-sdl2-ds](https://github.com/DrSimp515/ai5-sdl2-ds)) with `--latin-text`.
* **Text parser** (`src/core/mes/text_parser.c`):
  * fixes `switch (++(*p))` in `read_string` (it incremented the character
    instead of the pointer, so no escape was ever recognised) and accepts `\\`
    there;
  * accepts `\r` and `\"` when counting columns and when encoding a
    substitution;
  * splits a substitution into zenkaku and half-width runs
    (`push_mixed_text`) instead of classifying the whole text by its first
    character;
  * Latin characters always go into a STR statement;
  * no longer crashes when the translation file is empty or ends in blank lines.
* **Size calculation** (`src/core/mes/size.c`): measures text statements with
  escapes correctly (`\X` = 2 bytes, `\x` = 1, `\n \t \r \" $ \\` = 1;
  an invalid escape is an error), and plain text is measured in Shift-JIS bytes
  instead of UTF-8 bytes. It must agree with `pack_string`, otherwise jump
  addresses end up shifted.
* **Packing** (`src/core/mes/pack.c`): `pack_string` understands `\r` and `\"`.
* **Flat format** (`src/core/mes/print.c`, `src/core/mes/flat_parser.c`):
  text is escaped on output; the parser reports a malformed `\X` with
  `PARSE_ERROR` instead of aborting, and half-width statements now interpret
  `\"`, `\\`, `\n`, `\t`, `\$` and `\xNN`.
* **Decompiling YU-NO (English)**: thanks to the libai5-ds parser changes, all
  904 scripts of `zMES.ARC` decompile (the original parser handles 20 of 904).

Known caveats: the compiler drops empty text statements (`01 00` / `02 00`) and
rewrites unprefixed text chains with a prefix and terminator. The text the VM
reads is the same, but this is why only 20 of the 904 scripts recompile
byte-identical; test in a real scene.

Game Support
------------

Only the games listed below have been tested. The string listed under "Option
Name" should be given using the `--game` command when working with that game's
files (e.g. `arc extract --game=doukyuusei -o out doukyuusei/mes.arc`).

| Option Name | Game                                             | Status                        |
| ----------- | ------------------------------------------------ | ----------------------------- |
| aishimai    | 愛姉妹 ～二人の果実～                            | OK                            |
| beyond      | ビ・ ヨンド ～黒大将に見られてる～               | Several files don't decompile |
| doukyuusei  | 同級生 Windows版                                 | One file doesn't decompile    |
| isaku       | 遺作 リニューアル                                | OK                            |
| koihime     | 恋姫                                             | OK                            |
| yukinojou   | あしたの雪之丞                                   | OK                            |
| yuno        | この世の果てで恋を唄う少女YU-NO (エルフclassics) | OK                            |

Building
--------

First install the dependencies:

* meson
* ninja

Then build the tools with meson,

    mkdir build
    meson build
    ninja -C build

Usage
-----

All of the tools are accessed through the single `elf` executable. Running
`elf` or any command without arguments will print the relevant usage
instructions. E.g.

    elf
    elf mes
    elf mes decompile

The currently implemented commands are:

    elf anim compile   - Compile an animation file
    elf anim decompile - Decompile an animation file
    elf anim render    - Render an animation file
    elf arc  extract   - Extract an archive file
    elf arc  list      - List the contents of an archive file
    elf arc  pack      - Create/modify an archive file
    elf ccd  unpack    - Unpack a .ccd file
    elf eve  unpack    - Unpack a .eve file
    elf cg   convert   - Convert an image file to another format
    elf mes  compile   - Compile a .mes file
    elf mes  decompile - Decompile a .mes file
    elf mpx  unpack    - Unpack a .mpx file
    elf save get-flag  - Get the value of a flag from a save file
    elf save info      - Get game-specific info about a save file

### How-To

[Text Replacement](README-text.md)  
[Archive Extraction/Creation/Modification](README-arc.md)

Source Code
-----------

The source code is available [on github](https://github.com/nunuhara/elf-tools).

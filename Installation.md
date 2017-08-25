How to install:
  * Download [OpenRA-Source - Release-20161019](https://github.com/OpenRA/OpenRA/archive/release-20161019.zip)
  * Download [D2-Source](https://github.com/OpenRA/d2/archive/master.zip)
  * Extract both files, rename the `d2-master` folder to `d2` and move it into the just extracted OpenRA-Source folder  
  -> OpenRA-release-20161019/mods
  * Open a commandline in `/OpenRA-release-20161019/mods/d2/OpenRA.Mods.D2` and run `make` (win) or `./build.sh` (linux)
    * if the build fails on linux, run `xbuild` then `cp bin/Debug/OpenRA.Mods.D2.dll ..`
  * Now download the [Original Game](http://www.abandonia.com/en/games/36/Dune+II+-+The+Building+of+a+Dynasty.html) and copy following files: 
    - `ATRE.PAK`
    - `DUNE.PAK`
    - `FINALE.PAK`
    - `HARK.PAK`
    - `INTRO.PAK`
    - `ORDOS.PAK`
    - `VOC.PAK`
  * Paste those files into `Documents/OpenRA/Content/d2` (if the d2 folder doesnt exist, create it)
  * You should be able to start the just built OpenRA-version and select d2 in the modchooser (Linux: `cd ../../..` then `mono OpenRA.exe`)
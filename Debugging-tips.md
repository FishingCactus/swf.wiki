To generate a lime debug build so that you can attach to it using Visual Studio:

    cd tools
    openfl rebuild windows -debug
    mv ../../lime/ndll/Windows/lime-debug.ndll ../../lime/ndll/Windows/lime.ndll
    haxe build.hxml -debug
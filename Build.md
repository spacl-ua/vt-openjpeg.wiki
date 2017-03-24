# Download the source code
There are two ways of downloading the latest version of the vt-openjpeg project
* Download the zip file at https://github.com/yzlinaz/vt-openjpeg/archive/master.zip
* Git clone with a git client:
        ```git clone  https://github.com/yzlinaz/vt-openjpeg.git```

# Build and Installation 
## Unix/Linux

The easiest way of building the project is to use the cmake & make system provided by the original Openjpeg project, i.e. at the current folder type
```
        cmake .
        make
```
Optionally, you can make a system-wide installation with
        ```sudo make install```
The compressor and decompressor are created at
 `bin/opj_compress` (compressor)
 `bin/opj_decompress` (decompressor)

## Windows
	TODO
## Mac-OS
	TODO

More build and installation options (e.g. Using third-party library for TIFF/PNG format) can be achieved by following the instruction provided in [INSTALL](https://github.com/yzlinaz/vt-openjpeg/blob/master/INSTALL)





# Details on folders hierarchy

* src(__symobol "+" denotes the particular folder has been modified from the original OpenJpeg implementation to enable VT-optimized encoding__)
  * lib
    * __openjp2(+)__: contains the sources of the openjp2 library (Part 1 & 2), which contains modification for VT-optimized encoder.
    * openjpwl: contains the additional sources if you want to build a JPWL-flavoured library.
    * openjpip: complete client-server architecture for remote browsing of jpeg 2000 images.
    * openjp3d: JP3D implementation
    * openmj2: MJ2 implementation
  * bin: contains all applications that use the openjpeg library
    * __hvs__: contains C code to calculate quantization stepsizes based on JND value
    * common: common files to all applications
    * __jp2(+)__: a basic codec, which is able to encode/decode  VT-optimized codestream besides the original OpenJPEG codec functionality
    * mj2: motion jpeg 2000 executables
    * jpip: OpenJPIP applications (server and dec server)
      * java: a Java client viewer for JPIP
    * jp3d: JP3D applications
      * tcltk: a test tool for JP3D
    * wx
      * OPJViewer: gui for displaying j2k files (based on wxWidget)
* __matlab(+)__: contains the matlab toolbox for VT measurement
* __vt_tests(+)__: contains shell script example that illustrates interface of the encoder.
* __data(+)__: contains example VT measurement data.
* wrapping
  * java: java jni to use openjpeg in a java program
* thirdparty: thirdparty libraries used by some applications. These libraries will be built only if there are not found on the system. Note that libopenjpeg itself does not have any dependency.
* doc: doxygen documentation setup file and man pages
* cmake: cmake related files


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/spacl-ua/vt-openjpeg/blob/master/vt_tests/examples/lighthouse.bmp.jp2_zoom.png|Comparison]]<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/spacl-ua/vt-openjpeg/blob/master/vt_tests/examples/monarch.bmp.jp2_zoom.png|Comparison]]<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/spacl-ua/vt-openjpeg/blob/master/vt_tests/examples/sailing2.bmp.jp2_zoom.png|Comparison]]<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/spacl-ua/vt-openjpeg/blob/master/vt_tests/examples/womanhat.bmp.jp2_zoom.png|Comparison]]<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[https://github.com/spacl-ua/vt-openjpeg/blob/master/vt_tests/examples/parrots.bmp.jp2_zoom.png|Comparison]]<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
__Uncompressed__&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;__Visually-optimized__ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
__MSE-optimized__<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Fixed Visual Quality @ 1 JND&nbsp;&nbsp;&nbsp;&nbsp;Fixed PSNR @ 36.5 dB<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.2 bpp in average  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0.2 bpp in average


vt-openjpeg is an open-source implementation of visually-optimised JPEG 2000 encoding, which is derived from OpenJpeg.
It also contains a matlab toolbox that measures visual threshold (VT) of each wavelet coefficients subbands.
The VT-based JPEG 2000 encoder is described in Reference[1,4], and the VT measurement procedures are described in Reference[1,2,3].

#Installation
## Download the source code
There are two ways of downloading the latest version of the vt-openjpeg project
* Download the zip file at https://github.com/spacl-ua/vt-openjpeg/archive/master.zip 
* Git clone with a git client:
	```git clone  https://github.com/spacl-ua/vt-openjpeg.git```

## Build and Installation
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

More build and installation options (e.g. Using third-party library for TIFF/PNG format) can be achieved by following the instruction provided in [INSTALL](https://github.com/spacl-ua/vt-openjpeg/blob/master/INSTALL)   

# Quick Manual
The most simple way of running the encoder is by specifiying a desired visual quality, i.e. a single-number JND value.
For example to encode an image at JND 1 (commonly refered as perceptually lossless), simply use the following command:

```
opj_compress -i test.bmp -o test.jp2 -I -JND 1 -monitor ../data/asus-pa328q.txt
```

In the above example, the monitor parameter is set in ../data/asus-pa328q.txt.
For more advanced usage please refer to the [Usage](https://github.com/spacl-ua/vt-openjpeg/wiki/Usage) page.



# Reference:
[1] H. Oh, A. Bilgin and M. W. Marcellin, "Visually Lossless Encoding for JPEG2000," in IEEE Transactions on Image Processing, vol. 22, no. 1, pp. 189-201, January, 2013.

[2] A. B. Watson and D. G. Pelli, "QUEST: A Bayesian adaptive psychometirc method," Perception and psychophysics, vol. 33, no. 2, February, 1983.

[3] "Psychtoolbox-3 software [online].", http://psychtoolbox.org/.

[4] Feng Liu, Yuzhang Lin, Eze L. Ahanonu, Michael W. Marcellin, Amit Ashok, Elizabeth A. Krupinski and Ali Bilgin, "Visibility Thresholds for Visually Lossy JPEG2000," Proc. SPIE 9971, Applications of Digital Image Processing XXXIX, 99711P, September, 2016. 

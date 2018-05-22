The core functionality of the visually-optimized JPEG2000 encoder includes creating JPEG-2000 standard-compliant codestream that is optimized given visual threshold (VT). The codestream can be organized either as a single-layer codestream with one VT or progressive multi-layer codestream with improving visual quality.

# Basic Usage: compression by JND level
```
opj_compress -i test.bmp -o test.jp2 -I -JND 1 -monitor ../data/asus-pa328q.txt
```
# Advanced Usage: fine tuning of the encoder

```
opj_compress -i test.bmp -o test.jp2 -I -JND 1 -lum_chrom_balance 4 -monitor ../data/asus-pa328q.txt
```
Set `-lum_chrom_balance` flag to a higher number to allocates more bits to chrominance channel to reduce color distortion in the supra-threshold regime



# Octave 8.4.0 bundle for Kaggle kernels

Prebuilt Octave 8.4.0 (Ubuntu 24.04 `noble` .deb packages, unpacked) for use
inside Kaggle kernels, where Octave is absent from the image and `apt-get`
install times out.

Contents of the release asset `octave-bundle-v8.tar.gz` (~73 MB, 4 503 entries,
251 symlinks preserved):
- `octave` 8.4.0-1build5 + `octave-image` 2.14.0 + `octave-statistics` 1.6.3
  + `octave-signal` 1.4.5 + `octave-optim` 1.6.2 (+ `struct`, `control`)
- thinned tree (209 MB unpacked): docs/man pages, GPU/HPC libs, javascript/
  MathJax, perl5, texinfo, libwacom removed — verified unused by `ldd`
- `octave-shim` (second asset): drop it in `$BUNDLE/bin/octave`, put
  `$BUNDLE/bin` first on `PATH`, then `octave --version` works.

Why hosted here: the Kaggle dataset pipeline rejected 7 consecutive
versions of this bundle (single zip, split zips, single .tar, conda env),
so kernels download the tar directly instead of mounting a dataset.

sha256 of the tar: `c3d3caefa7f35c16b5d943b95709bbab86e368bf5c0f94fd29fa8e1316298489`

Verified: local GSA smoke test on a mini tile passes (output sha256
`63b26649a8c20b15cd9b57a240b50378dcd05326992e525d14821c8a7c8702ff`).

Used by: hyperspectral/multispectral data fusion for mineral mapping
survey — classical-method anchors (Cuprite, Pavia, CAVE, unmixing)
on Kaggle, account `fatimazahra92`.

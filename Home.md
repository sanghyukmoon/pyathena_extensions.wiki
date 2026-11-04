Some compute nodes doesn't have latex, preventing matplotlib from using latex font. Install texlive by
```bash
$ wget https://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
$ perl ./install-tl --scheme=basic -texdir="$HOME/texlive/2026" --no-doc-install --no-src-install --no-gui --no-interaction
$ export PATH="$HOME/texlive/2026/bin/aarch64-linux:$PATH"
$ tlmgr install cm-super type1cm geometry underscore
```

Similarly, you may need to install ffmpeg to create movie.

First, install x264
```bash
$ git clone https://code.videolan.org/videolan/x264.git
$ cd x264
$ ./configure --prefix="$HOME/.local" --enable-static --enable-pic --disable-cli
$ make -j4
$ make install
$ export PKG_CONFIG_PATH="$HOME/.local/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
$ pkg-config --modversion x264
```
Then, install ffmpeg
```bash
$ git clone https://git.ffmpeg.org/ffmpeg.git
$ ./configure --prefix="$HOME/.local" --enable-gpl --enable-libx264
$ make -j4
$ make install
```
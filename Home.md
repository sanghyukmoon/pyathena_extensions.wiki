Some compute nodes doesn't have latex, preventing matplotlib from using latex font.

Install texlive

```bash
$ perl ./install-tl --scheme=basic -texdir="$HOME/texlive/2026" --no-doc-install --no-src-install --no-gui --no-interaction
$ export PATH="$HOME/texlive/2026/bin/aarch64-linux:$PATH"
$ tlmgr install cm-super type1cm geometry underscore
```
I use Fedora 27 for this.
```
$ sudo dnf -y install
    gcc \
    gcc-c++ \
    diffstat \
    chrpath \
    texinfo \
    perl-Thread-Queue \
$ git clone <my-meta-intel-edison>
$ (cd meta-intel-edison && git checkout rocko)
$ make -f meta-intel-edison/utils/Makefile.mk setup
$ pushd out/linux64
$ . poky/oe-init-build-env
$ bitbake edison-image

```
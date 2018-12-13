This instruction explains step by step how to build a platform image including Chromium ozone-gbm using Yocto.
First, please see [the yocto document](http://www.yoctoproject.org/docs/1.8/yocto-project-qs/yocto-project-qs.html) to install dependent packages.

## Build a platform image with Yocto.
### Clone Yocto recipe repositories that need to build Chromium.
```
$ mkdir yocto
$ cd yocto/
$ git clone https://github.com/joone/poky.git
$ cd poky
$ git checkout pyro_gbm  (latest stable branch)
$ cd ..
$ git clone https://github.com/joone/meta-browser
$ git clone https://github.com/imyller/meta-nodejs.git
$ git clone git://git.yoctoproject.org/meta-intel.git
$ git clone git://git.openembedded.org/meta-openembedded
```
### Checkout ozone_gbm_69 branch.
```
$ cd meta-browser
$ git checkout ozone_gbm_69
$ cd ../yocto/poky
$ source oe-init-build-env
$ cd build
```
### Edit the Yocto build configuration
You need edit bblayer.conf and local.conf in the generated conf folder as follows:
```
$ vi conf/bblayer.conf
```
Add meta-browse.
```
BBLAYERS ?= " \
/home/joone/git/yocto/poky/meta \
/home/joone/git/yocto/poky/meta-yocto \
/home/joone/git/yocto/meta-browser \
/home/joone/otc/yocto/meta-intel \
/home/joone/otc/yocto/meta-openembedded/meta-oe \
/home/joone/otc/yocto/meta-openembedded/meta-filesystems \
"
```
```
$ vi conf/local.conf
```
Add following line to to include chromium and its dependencies in the image.
```
IMAGE_INSTALL_append = " chromium"
CORE_IMAGE_EXTRA_INSTALL += "libgles2-mesa libegl"

```
Also, you can select a specific target machine as follows: (default: qemux86)
```
MACHINE ?= "intel-corei7-64"
```

Build Chromium and create an image using bitbake command.
```
$ bitbake core-image-weston
```
In case of building only content_shell,
```
$ bitbake chromium
```

## Run your target image on Intel compute stick or MinnowBoard Max
First, you need to create a USB image as follows:
```
$ cd tmp/deploy/images/<build_arch_dir>
$ sudo dd if=<image_name>.hddimg of=/dev/sdc bs=1M; sync
```

If the board does not boot automactically, you can boot it manually from the EFI shell as follows:
```
Shell> fs0:
Shell> bootx64
```
You can test ozone-gbm by running ozone-demo:
```
$ /usr/lib/chromium/ozone-demo
$ /usr/lib/chromium/content_shell --ozone-platform=gbm --no-sandbox
```
Run content_shell
```
$ /usr/lib/chromium/content_shell --ozone-platform=gbm --no-sandbox https://github.com/joone/wiki/blob/master/performance_test_web_graphics.md
```
## Tips
Show frame rate counter and GPU memory usage
```
--show-fps-counter --vmodule="head*=1" --enable-logging=stderr
```

Show log information
```
--enable-logging=stderr --v=2
```

### Find the build files
```
$ cd ~yocto/poky/build/tmp/work/core2-64-poky-linux/chromium/67.../chromium-67.../out/Release
```
### To recompile your source code if you update the extracted code from a tarball under poky/build/tmp/...
```
$ bitbake -f -c compile chromium
```
note: this change will be removed when you change your build configration.

## References
* https://layers.openembedded.org/layerindex/branch/master/recipes/
* http://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html
* https://github.com/ds-hwang/wiki/wiki/build-chromium-on-yocto
* https://wiki.yoctoproject.org/wiki/Tracing_and_Profiling


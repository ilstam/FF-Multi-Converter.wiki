**Contents**

1. [Ubuntu Vivid build](#ubuntu-vivid-build)
* [Stable release](#stable-release)
* [Development release](#development-release)
* [Install without optional dependencies](#install-without-optional-dependencies)
* [Uninstall and remove ppa](#uninstall-and-remove-ppa)
* [Links](#links)

**Note:**

The stable/unstable ppas are working fine on ubuntu versions before vivid, but provide outdated ffmulticonverter versions. In that case, consider [installing from source](https://github.com/Ilias95/FF-Multi-Converter/wiki/Installing-from-source) instead.

## Ubuntu Vivid build
There's a build of 1.7.0 availale for the latest (15.04) Ubuntu version, on launchpad: https://launchpad.net/~anton50489/+archive/ubuntu/test-updates/+build/7385760

Just download the [deb](https://launchpad.net/~anton50489/+archive/ubuntu/test-updates/+build/7385760/+files/ffmulticonverter_1.7.0%7Ebuild1_all.deb) package, open it with Software Center and install it as usual.

## Stable release

To add the ppa to your system resources and install ffmulticonverter, open a terminal and type: 

`sudo add-apt-repository ppa:ffmulticonverter/stable`

`sudo apt-get update`

`sudo apt-get install ffmulticonverter`

## Development release

Just change ppa name to `ppa:ffmulticonverter/unstable` and type the same commands as above.

## Install without optional dependencies

By default ffmulticonverter will bring all of its optional dependencies (ffmpeg, imagemagick, unoconv) as well.

If you wish, you can install ffmulticonverter alone:

`sudo apt-get install --no-install-recommends ffmulticonverter`

Then you can install the rest of the dependencies separately, depending on what you want to convert:
 * For video conversions: `sudo apt-get install ffmpeg`
 * For image conversions: `sudo apt-get install imagemagick`
 * For document conversions: `sudo apt-get install unoconv`

## Uninstall and remove ppa

`sudo apt-get autoremove ffmulticonverter`

`sudo add-apt-repository --remove ppa:ffmulticonverter/stable`

## Links

 * http://ppa.launchpad.net/ffmulticonverter/stable/ubuntu/pool/main/f/ffmulticonverter/
 * http://ppa.launchpad.net/ffmulticonverter/unstable/ubuntu/pool/main/f/ffmulticonverter/
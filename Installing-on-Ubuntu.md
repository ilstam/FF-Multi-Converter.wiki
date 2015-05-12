**Contents**

1. [Stable release](#stable-release)
* [Development release](#development-release)
* [Install without optional dependencies](#install-without-optional-dependencies)
* [Uninstall and remove ppa](#uninstall-and-remove-ppa)
* [Links](#links)

**Note:**

Unfortunately, no packages are available for vivid (15.04) at the moment.
The following ppas are working fine on older ubuntu versions, but provide outdated ffmulticonverter versions.
Consider [installing from source](https://github.com/Ilias95/FF-Multi-Converter/wiki/Installing-from-source) instead.

We' re in need of a new Ubuntu packager.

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
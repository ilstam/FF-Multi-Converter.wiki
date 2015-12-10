**Contents**

1. [Installation](#installation)
* [Install without optional dependencies](#install-without-optional-dependencies)
* [Uninstall and remove ppa](#uninstall-and-remove-ppa)

## Installation

To add the available ppa to your system resources and install ffmulticonverter, open a terminal and type: 

`sudo add-apt-repository ppa:anton+/photo-video-apps`

`sudo apt-get update`

`sudo apt-get install ffmulticonverter`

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

`sudo add-apt-repository --remove ppa:anton+/photo-video-apps`
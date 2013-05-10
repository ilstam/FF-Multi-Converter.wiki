## Stable release

To add the ppa to your system resources and install ffmulticonverter, open a terminal and type: 

`sudo add-apt-repository ppa:ffmulticonverter/stable`

`sudo apt-get update`

`sudo apt-get install ffmulticonverter`

By default ffmulticonverter will bring all of its optional dependencies (ffmpeg, pythonmagick, unoconv) as well.

If you wish, you can install ffmulticonverter alone and then install only the optional dependencies you like manually:

`sudo apt-get install --no-install-recommends ffmulticonverter`

Then you can install the rest of the dependencies separately, depending on what you want to convert:
 * If you wish to convert videos, install ffmpeg: `sudo apt-get install ffmpeg`
 * If you wish to convert documents, install unoconv: `sudo apt-get install unoconv`
 * If you wish to convert images, install python imagemagick: `sudo apt-get install python-pythonmagick`

## Development release

Just change ppa name to `ppa:ffmulticonverter/unstable` and type the same commands as above.
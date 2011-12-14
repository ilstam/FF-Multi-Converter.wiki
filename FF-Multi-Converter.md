![FF Multi Converter logo](http://desmond.imageshack.us/Himg221/scaled.php?server=221&filename=ffmulticonverter.png&res=medium)

FF Multi Converter is a GUI application that converts multiple file formats to different extensions ,
using and combining other programs. The application supports Audio, Video, Image and Document file formats.
It uses ffmpeg for audio/video files, unoconv for document files (which uses the OpenOffice's UNO bindings) 
and PIL library for image file convertions. It also offers recursively conversions (same type or extension).

Screenshots: https://github.com/Ilias95/FF-Multi-Converter/wiki/Screenshots

Supported formats: https://github.com/Ilias95/FF-Multi-Converter/wiki/Supported-formats
## Requirements and Dependencies
To run this program you need: python 2, PyQt4

Dependencies: FFmpeg, Python Imaging Library (PIL), unoconv, Open/Libre office suite

The program does NOT require all dependencies to run. 
E.g. you can run the application even if you don't have PIL installed, but you will be able to convert
any other types except image files.

In an Ubuntu system you can install all requirements and dependencies with the command:

`sudo apt-get install python-qt4 ffmpeg unoconv`

Python, PIL and OpenOffice are already installed.

## Download and install

### Stable
* Ubuntu: https://github.com/Ilias95/FF-Multi-Converter/wiki/Installing-on-Ubuntu-and-Debian
* Arch Linux: https://aur.archlinux.org/packages.php?ID=54114
* Source: http://pypi.python.org/pypi/ffmulticonverter

### Development
* Ubuntu: https://github.com/Ilias95/FF-Multi-Converter/wiki/Installing-on-Ubuntu-and-Debian
* Arch Linux: https://aur.archlinux.org/packages.php?ID=54117

You can create a clone of the ffmulticonverter repository hosted at github with the command:

`git clone git://github.com/Ilias95/FF-Multi-Converter.git`

## Translations

At this moment FF Multi Converter is translated to just one language.

If you want to contribute with a translation to your local language check:
[FF-Multi-Converter/wiki/Translations](https://github.com/Ilias95/FF-Multi-Converter/wiki/Translations)

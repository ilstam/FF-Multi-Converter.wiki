![FF Multi Converter logo](http://desmond.imageshack.us/Himg221/scaled.php?server=221&filename=ffmulticonverter.png&res=medium)

FF Multi Converter is a GUI application that converts multiple file formats to different extensions ,
using and combining other programs. The application supports Audio, Video, Image and Document file formats.
It uses ffmpeg for audio/video files, unoconv for document files (which uses the OpenOffice's UNO bindings) 
and PIL library for image file convertions. It also offers recursively conversions (same type or extension).

Supported formats: https://github.com/Ilias95/FF-Multi-Converter/wiki/Supported-formats
## Requirements and Dependencies
To run this program you need: python 2, PyQt4

Dependencies: Python Imaging Library (PIL), FFmpeg, unoconv, Open/Libre office suite

The program does NOT require all dependencies to run. 
E.g. you can run the application even if you don't have PIL installed, but you will be able to convert
any other types except image files.

In an Ubuntu system you can install all requirements and dependencies with the command:

`sudo apt-get install python-qt4 ffmpeg unoconv`

Python, PIL and OpenOffice are already installed.

## Download and install

* Linux: http://pypi.python.org/pypi/ffmulticonverter/1.1.1
* AUR package for Arch Linux: https://aur.archlinux.org/packages.php?ID=54117
* Mac OS X: http://code.activestate.com/pypm/ffmulticonverter/

You don't have to compile the program. 
From application's directory just run: `sudo ./setup.py install`

You will find it at at Applications menu in Gnome/Unity or you can execute from terminal by typing ffmulticonverter.

## Free Software

* Copyright (C) 2011 Ilias Stamatis < stamatis.iliass@gmail.com > 
* License: [GPL 3](http://www.gnu.org/copyleft/gpl.html)
* Source code: https://github.com/Ilias95/FF-Multi-Converter

![ffmulticonverter-image1](http://desmond.imageshack.us/Himg10/scaled.php?server=10&filename=ffmulticonverterimage1.png&res=medium)

![ffmulticonverter-image2](http://desmond.imageshack.us/Himg233/scaled.php?server=233&filename=ffmulticonverterimage2.png&res=medium)

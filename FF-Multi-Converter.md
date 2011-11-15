![FF Multi Converter logo](http://desmond.imageshack.us/Himg221/scaled.php?server=221&filename=ffmulticonverter.png&res=medium)

Ο FF Multi Converter είναι μια γραφική εφαρμογή γραμμένη σε Python2 και PyQt4 με την οποία μπορείτε να μετατρέψετε αρχεία Video, Ήχου, Εικόνας και Έγγραφα κειμένου σε διάφορες διαφορετικές επεκτάσεις. Το πρόγραμμα χρησιμοποιεί και συνδυάζει τον ffmpeg (για αρχεία Video/Ήχου), την βιβλιοθήκη PIL (για μετατροπές εικόνων) καθώς και την σουίτα Open/Libre office μέσω του unoconv (για έγγραφα κειμένου). Διαθέσιμη δυνατότητα μετατροπής αρχείων αναδρομικά, ίδιου τύπου ή ίδιας κατάληξης.

H εφαρμογή είναι διαθέσιμη μόνο σε συστήματα Linux.

Υποστηριζόμενες επεκτάσεις: [https://github.com/Ilias95/FF-Multi-Converter/wiki/Υποστηριζόμενες-επεκτάσεις](https://github.com/Ilias95/FF-Multi-Converter/wiki/%CE%A5%CF%80%CE%BF%CF%83%CF%84%CE%B7%CF%81%CE%B9%CE%B6%CF%8C%CE%BC%CE%B5%CE%BD%CE%B5%CF%82-%CE%B5%CF%80%CE%B5%CE%BA%CF%84%CE%AC%CF%83%CE%B5%CE%B9%CF%82)
## Απαιτήσεις
Python2, PyQt4, PIL, ffmpeg, unoconv, Open/Libre office

Σε σύστηματα με Ubuntu όπου python, PIL και LibreOffice είναι ήδη εγκατεστημένα, για εγκατάσταση των υπόλοιπων εξαρτήσεων δίνουμε:

`sudo apt-get install python-qt4 ffmpeg unoconv`

Να σημειωθεί ότι δεν είναι όλες οι εξαρτήσεις απαραίτητες για την λειτουργία του προγράμματος!
Πχ. αν δεν έχετε εγκατεστημένο το unoconv μπορείτε να κάνετε μετατροπές εικόνας, ήχου, video αλλά δεν θα μπορείτε να μετατρέψετε έγγραφα κειμένου μέχρι να το εγκαταστήσετε.

## Λήψη και εγκατάσταση

Λήψη από: https://github.com/Ilias95/FF-Multi-Converter/tarball/master και αφού μεταβείτε στον κατάλογο του προγράμματος εκτελείτε: `sudo ./setup.py install`

Εναλλακτικά εκτελείτε την παρακάτω εντολή σε μία γραμμή:

`cd ; rm -rf Ilias95-FF-Multi* ; wget https://github.com/Ilias95/FF-Multi-Converter/tarball/master -O ffmulticonverter1.0.tar.gz ; tar xzf ffmulticonverter1.0.tar.gz ; cd Ilias95-FF-Multi* ; sudo ./setup.py install`

Θα βρείτε την εφαρμογή στο μενού Εφαρμογές του Gnome/Unity ή εκτελείτε δίνοντας ffmulticonverter σε τερματικό.
## Free Software

* Copyright (C) 2011 Ηλίας Σταμάτης < il.stam@yahoo.gr > 
* Άδεια χρήσης: [GPL 3](http://www.gnu.org/copyleft/gpl.html)
* Κώδικας: https://github.com/Ilias95/FF-Multi-Converter

Current Version: 1.0.2

![ffmulticonverter-image1](http://desmond.imageshack.us/Himg32/scaled.php?server=32&filename=ffmulticonverterimage1.png&res=medium)

![ffmulticonverter-image2](http://desmond.imageshack.us/Himg88/scaled.php?server=88&filename=ffmulticonveterimage2.png&res=medium)
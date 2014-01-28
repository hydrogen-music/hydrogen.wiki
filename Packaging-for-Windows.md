***
### ! WARNING : the content of this page may be out of date (it will be updated soon) !
***


**Tools used:**

* TortoiseSVN  http://tortoisesvn.net/downloads
* QT4 / mingw bundle  http://www.qtsoftware.com/downloads/sdk-windows-cpp
* NSIS  http://nsis.sourceforge.net
* libarchive  http://gnuwin32.sourceforge.net/packages/libarchive.htm
* libsndfile  http://www.mega-nerd.com/libsndfile/#Download

**Build Hydrogen**

1. Install QT4 and the MinGW Compiler and add everything to your PATH (or use the QT shell to compile hydrogen) 
2. Be sure that QTDIR is set correctly

3. Download hydrogen with TortoiseSVN ( Repository:  http://svn.assembla.com/svn/hydrogen/trunk/ )
4. Install pthreads as described here:  http://www.mythtv.org/wiki/MythTV_on_Windows#libpthread

5. Install libarchive ( Note: You may have to edit archive_entry.h. Line 325 should read then: "struct archive_entry_linkresolver;")

6. Install libsndfile to the default location

7. Get a version.cpp and config.h from a linux(scons) build and put it in your hydrogen folder.

8. Disable portaudio for the moment, see features.pri and gui.pro/libs.pro. Run "qmake" followed by "mingw32-make".

9. Copy mingwm10.dll, libarchive2.dll, bzip2.dll, zlib1.dll, libsndfile-1.dll,Qt4Gui.dll, Qt4Core.dll, Qt4Xml.dll, Qt4Network.dll, pthreadGC2.dll to your hydrogen directory

Portaudio

If you've finished the steps above, you will end up with a nice hydrogen executable but without any audio output. For portaudio: Get  http://www.portaudio.com/archives/pa_stable_v19_20071207.tar.gz and put the "portaudio" folder in your hydrogen folder. Check gui.pro and libs.pro and remove the comments at the start of the portaudio-related lines. Apply the portaudio patch in the patches directory. Download the jack sourcecode(!) and retrieve the portaudio_x86.dll from it.
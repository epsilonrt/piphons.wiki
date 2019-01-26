The compilation requires a compiler [g ++](https://gcc.gnu.org) managing [C++14](https://en.wikipedia.org/wiki/C%2B%2B14), the compilation has been made with gcc version 6.3.0 20170516. This compiler is usually installed with a complete tool chain on Linux systems used on Pi boards.

The dependencies are as follows:

* libpiduino-dev which provides [libpiduino](https://github.com/epsilonrt/piduino) for access to the GPIO
* libttspico-dev which provides [Pico TTS](https://developer.android.com/reference/android/speech/tts/TextToSpeech) which is the engine of speech synthesis retained by android.
* libasound2-dev which provides [alsa](https://www.alsa-project.org/main/index.php/Main_Page) to access the sound output.  

To build from sources you must do the following:

    sudo apt update
    sudo apt install libpiduino-dev libttspico-dev libasound2-dev pkg-config cmake
    git clone https://github.com/epsilonrt/piphons.git
    cd piphons
    mkdir cmake-build-Release
    cd cmake-build-Release
    cmake ..
    make 
    sudo make install
    sudo ldconfig

To uninstall:

     cd cmake-build-Release
     sudo make uninstall

## Debian packages

You can also generate Debian packages with:

     cd cmake-build-Release
     rm -fr *
     cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
     sudo apt-get install fakeroot
     fakeroot make package

then install them:

     sudo apt install ./*.deb

## Doxygen documentation

To generate documentation in HTML format, you must install the pre-requisites:

     sudo apt-get install doxygen doxygen-latex doxygen-doc doxygen-gui graphviz

then built the doc:

     cd cmake-build-Release
     cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release  -DPIPHONS_WITH_DOXYGEN_DOC=1 ..
     fakeroot make package


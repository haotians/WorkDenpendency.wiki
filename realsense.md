#### Copy librealsense.zip to lib_install dir under home dir then extract.
    sudo apt-get install libusb-1.0-0-dev
    cd librealsense
    sudo apt-get install libglfw3-dev
    sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/
    sudo udevadm control --reload-rules && udevadm trigger
####  sudo gedit /etc/apt/sources.list and then uncomment all lines started with "# deb-src xxxxxx"     
    sudo apt-get update
####  ./scripts/patch-uvcvideo-16.04.simple.sh and press Enter when required choice all the way.
    sudo modprobe uvcvideo
    sudo dmesg | tail -n 50
    make -jx (x means the number of cpu cores that you wanna use to compile, total number minus one cores is recommended)
    sudo make install
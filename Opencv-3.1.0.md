## OpenCV
#### Extract OpenCV and opencv_contrib to lib_install dir
#### cd to OpenCV's dir
    mkdir build && cd build
    sudo apt-get install libgtk2.0-dev pkg-config
#### Add "set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -D_FORCE_INLINES")"  (This is for whom wants to compile Opencv with cuda)
    cmake -D CMAKE_BUILD_TYPE=Release -D CUDA_GENERATION=Auto -D BUILD_NEW_PYTHON_SUPPORT=ON -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules/ ..
    make -jx
    sudo make install
    cd lib
    sudo cp libopencv_aruco.so.3.1 /usr/lib(This is for whom wants to compile Opencv with ARUCO lib)
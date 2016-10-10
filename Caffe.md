####4. Caffe
###### sudo gedit /usr/local/cuda-7.5/include/host_config.h to comment "#error -- unsupported GNU version! gcc versions later than 4.9 are not supported!"
###### caffe dependency
    sudo apt-get install libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libhdf5-serial-dev protobuf-compiler libgflags-dev libgoogle-glog-dev liblmdb-dev libatlas-base-dev protobuf-compiler
    sudo apt-get install --no-install-recommends libboost-all-dev
###### Extract Caffe in lib_install file and change dir to caffe
###### gedit CMakeLists.txt. Insert "set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -D_FORCE_INLINES")" between 1st and 2nd line.
    mkdir build && cd build
    cmake ..
    make -jx
    sudo make install
    make runtest -jx(optional, not a must)
    sudo cp ./lib/libcaffe.so.1.0.0-rc3 /usr/lib
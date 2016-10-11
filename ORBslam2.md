### Dependency
    sudo apt-get install libblas-dev
    sudo apt-get install liblapack-dev
    sudo apt-get install libeigen3-dev

### Pangolin
    git clone https://github.com/stevenlovegrove/Pangolin.git
    sudo apt-get install libglew-dev
    cd Pangolin
    mkdir build
    cd build
    cmake ..
    make -j3

### ORB-SLAM2
    git clone https://github.com/raulmur/ORB_SLAM2.git
    cd ORB_SLAM2
    chmod +x build.sh

###### edit CMakeLists.txt, change find_package(OpenCV 2.4.10 REQUIRED) to find_package(OpenCV REQUIRED), find_package(Eigen3 3.1.0 REQUIRED) to find_package(Eigen3 REQUIRED)

###### edit ORB_SLAM2/Thirdparty/g2o/g2o/solvers/linear_solver_eigen.h, in line 56, replace SparseMatrix::Index by int

###### edit build.sh, change last line from make -j to make -j3

    ./build.sh

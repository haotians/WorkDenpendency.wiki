### Octomap(default method, should build octomap and octovis together)
    git@github.com:OctoMap/octomap.git
    sudo apt-get install libqt4-dev qt4-qmake libqglviewer-dev
    cd octomap
    mkdir build 
    cd build
    cmake ..
    make -j3

### OctoVis(sometines octovis can't be build correctlly, however we have a plan B)
    sudo apt-get update
    sudo apt-get install octovis
## Nvidia Graphic Card's driver installation:
    sudo apt-get update
#####Open System-Settings -> Software & Updates -> Additional-Drivers, select tested driver then click Apply Changes.


## Nvidia-cuda installation:
##### Go to the directory that u place ur cuda installation package. 
    sudo sh ./cuda_7.5.18_linux.run --override 
#####(Warning: DO NOT install Graphic device driver during the cuda installation duration!!!!!)
    sudo cp /usr/local/cuda/bin/nvcc /usr/bin/
##### Restart your computer


## CuDNN installation:
##### Go to the Nvidia offical site and download CuDNN package, then 
    cd folder/extracted/contents
    sudo cp include/cudnn.h /usr/local/cuda/include
    sudo cp lib64/libcudnn* /usr/local/cuda/lib64
    sudo chmod a+r /usr/local/cuda/lib64/libcudnn*
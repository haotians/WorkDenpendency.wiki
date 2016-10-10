#GPU Support
#####Nvidia Graphic Card's driver installation:
    sudo apt-get update
#####0.1.2. Open System-Settings -> Software & Updates -> Additional-Drivers, select tested driver then click Apply Changes.

##### Nvidia-cuda installation:
###### Go to the directory that u place ur cuda installation package. 
    sudo sh ./cuda_7.5.18_linux.run --override 
######(Warning: DO NOT install Graphic device driver during the cuda installation duration!!!!!)
    sudo cp /usr/local/cuda/bin/nvcc /usr/bin/
###### Restart your computer
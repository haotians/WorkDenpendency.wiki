Front-end: 
-> constant time complexity 
-> Fast ~20 Hz 
-> Extract visual features in the RGB image, get the depth of these features using the Depth image, than do a RANSAC rigid transformation estimation with the previous image using the corresponding 3D features (correspondences are found by matching 2D visual features between the RGB images). 

Back-end: 
-> linear complexity (when memory management of RTAB-Map is disabled) 
-> Don't have to be done at high framerate, so 1 Hz is used by default 
-> The graph is created here, where each node contains RBG and depth images with corresponding odometry pose. The links are transformation between each node. When the graph is updated, RTAB-Map compares the new image with all previous ones in the graph to find a loop closure. When a loop closure is found, graph optimization is done to correct the poses in the graph. 
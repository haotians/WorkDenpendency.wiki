#1. OpenCV imshow
    In dynamic library, if cv::imshow() method is used in the algorithm, REMEMBER to call cv::destoryallwindows() in the uninitialize() method when you quit the algorithm, or it may cause memory leak and uninitialize failure

#2. STL vector
    When you use vector for grouping Class objects, remember to check the according Class must have destructor!!! or you may find segmentation fault when calling push_back method.
 
### 0.Make sure you have installed librealsense and all the dependencies PCL needs
* librealsense Installation guide: 

    https://github.com/IntelRealSense/librealsense/blob/master/doc/installation.md

* PCL Installation guide: 

    https://github.com/huningxin/install_pcl_deps

**Note:If you want to generate a local documentation for PCL**
* $ sudo apt-get install doxygen graphviz sphinx3 python-pip
* $ sudo pip install sphinxcontrib-doxylink

### 1.Clone the source code from remote repository

* $ git clone https://github.com/lebronzhang/pcl.git

### 2.Create build direcrtory
* $ cd pcl
* $ mkdir pcl-build 
* $ cd pcl-build

### 3.Configure the dependencies and compile setting
* $ sudo ccmake .. (if you don't have ccmake, install it through **$ sudo apt-get install cmake-curses-gui**)
* press **c** to configure (if there is any warning message, press **q** to quit message page)
* press **t** to toggle advanced mode
* set **CMAKE_CXX_FLAGS** as **-std=c++11**
* set **WITH_DOCS** as **ON**, if you want to generate doc
* press **c** to configure
* press **g** to generate

### 4.Compile and build
* $ sudo make 

### 5.Check the doc and the librealsense_viewer
* doc index.html can be found at **doc/doxygen/html/index.html**
* viewer can be launched by **$ ./bin/pcl_librealsense_viewer**
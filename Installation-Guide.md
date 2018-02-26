# To install OpenCV (For Mac OSX users) 

## Using Homebrew

**STEP 1)** If you don't have **Homebrew** installed, paste below at a Terminal prompt. 

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)`

> more information is [here](https://brew.sh/)



**STEP 2)** If **Homebrew** are installed, install cmake 

`$ brew install cmake`

**STEP 3)** Clone these repos 

`$ git clone https://github.com/Itseez/opencv.git`

`$ git clone https://github.com/Itseez/opencv_contrib`

**STEP 4)**  We only need [tracking API](https://docs.opencv.org/3.0-beta/modules/tracking/doc/tracking.html) for this project, so just move 'tracking' directory from 'opencv_contrib/modules' directory to 'opencv/modules' directory 

`$ cd opencv_contrib/modules`

`$ mv tracking/ ../../opencv/modules/`

**STEP 5)** Install OpenCV 

`$ cd ../../opencv`

`$ mkdir build`

`$ cd build`

`$ cmake -D CMAKE_BUILD_TYPE=RELEASE \ -D CMAKE_INSTALL_PREFIX=/usr/local \ -D WITH_TBB=ON \ -D BUILD_NEW_PYTHON_SUPPORT=ON \ -D WITH_V4L=ON \ -D WITH_OPENGL=ON \ -D INSTALL_C_EXAMPLES=OFF \ -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules ..`

`$ make -j4`

`$ sudo make install`

If you have any problem installing let us know! 




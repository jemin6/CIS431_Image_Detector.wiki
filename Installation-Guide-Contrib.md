# To install OpenCV contrib(For Mac OSX users) 
which are the OpenCV's extra modules 

**STEP 1)** Clone the repo 
`git clone https://github.com/opencv/opencv_contrib.git`

**STEP 2)** Install tracking API
`cd opencv_contrib/modules` 

`mv tracking/ ../../opencv/modules/`

`cd ../../opencv/build`

`cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D WITH_TBB=ON \
      -D BUILD_NEW_PYTHON_SUPPORT=ON \
      -D WITH_V4L=ON \
      -D WITH_OPENGL=ON \
      -D INSTALL_C_EXAMPLES=OFF \
      -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules ..
`

> Add -D WITH_QT=ON if needed.

`make -j4`

`sudo make install`

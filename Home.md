Welcome to the 2015fallcase2 wiki!

我們希望在 case2 的專題中加入 OpenCV 與 Python3 的應用研究:

在 Windows 環境:

    http://docs.opencv.org/2.4/doc/tutorials/introduction/windows_install/windows_install.html

    http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv

    或者直接從 https://github.com/chiamingyen/kmol2016 git clone 可攜系統.

在 Ubuntu 環境:

    http://www.pyimagesearch.com/2015/07/20/install-opencv-3-0-and-python-3-4-on-ubuntu/

    14.04 LTS 於 2016.03.13 安裝, 步驟如下(其實 cmake, git 等套件先前已經安裝):

$ sudo apt-get update

$ sudo apt-get upgrade

$ sudo apt-get install build-essential cmake git pkg-config

$ sudo apt-get install libjpeg8-dev libtiff4-dev libjasper-dev libpng12-dev

$ sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev

$ sudo apt-get install libgtk2.0-dev

$ sudo apt-get install libatlas-base-dev gfortran

$ sudo apt-get install python3.4-dev

$ pip3 install numpy

$ cd

$ cd tmp

$ git clone https://github.com/Itseez/opencv.git

$ cd opencv

$ git checkout 3.1.0

$ cd ..

$ git clone https://github.com/Itseez/opencv_contrib.git

$ cd opencv_contrib

$ git checkout 3.1.0

$ cd opencv

$ mkdir build

$ cd build

$ cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
	-D INSTALL_C_EXAMPLES=OFF \
	-D INSTALL_PYTHON_EXAMPLES=ON \
    -D PYTHON_EXECUTABLE=$(which python3) \
	-D OPENCV_EXTRA_MODULES_PATH= ./../../opencv_contrib/modules \
	-D BUILD_EXAMPLES=ON ..

$ make -j4

$ sudo make install

$ sudo ldconfig
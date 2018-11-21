# Compile and install OpenCV

If it's the first time you build and install OpenCV, you will spend at least half a day (Just because I don't want to say one day) and even if it's not your first time you need 1h30 to compile.

## Dependencies

Update and upgrade your raspberry.
```
sudo apt update
sudo apt upgrade
sudo rpi-update
```

Install important tools and libraries.
```
sudo apt-get install build-essential cmake pkg-config
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk2.0-dev libgtk-3-dev
sudo apt-get install libatlas-base-dev gfortran
```

Install python header
```
sudo apt install python3 python3-setuptools python3-dev python3-numpy
```

Install pip and numpy/scipy
```
sudo apt install python3-pip
pip install numpy scipy
```

## Build OpenCV

Clone OpenCV and opencv_contrib:
```
sudo apt install git
git clone https://github.com/opencv/opencv.git
git clone https://github.com/opencv/opencv_contrib/
```

Build OpenCV with good parameters (Check them). Be aware with the path of `OPENCV_EXTRA_MODULES_PATH`.
```
cd opencv
mkdir build && cd build

cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_PYTHON_EXAMPLES=ON -D INSTALL_C_EXAMPLES=OFF -D OPENCV_EXTRA_MODULES_PATH=~/git/opencv_contrib/modules -D BUILD_opencv_java=OFF -D BUILD_EXAMPLES=ON -D BUILD_opencv_python3=ON -D BUILD_opencv_python2=OFF -D PYTHON_DEFAULT_EXECUTABLE=$(which python3) -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF ..
```
Make sure cmake finishes without errors.

## Add memory
Add virtual memory to compile without memory issues
```
sudo vim /etc/dphys-swapfile
```
And change `CONF_SWAPSIZE=100` to `CONF_SWAPSIZE=1024`
Continue with
```
sudo service dphys-swapfile stop
sudo service dphys-swapfile start
```

In the case you don't have enough space on your SD card, use the command
```
sudo raspi-config
```
Go in `Advanced Options` and select `Expand Filesystem`. It will resize your partition to use all the SD card space.

## Compile OpenCV

Compile OpenCV with the four cores
```
make -j4
```

## Install OpenCV

Install OpenCV
```
sudo make install
sudo ldconfig
```

And reboot
```
sudo reboot
```

Verify your installation in a python console
```
python3
```

And type
```python
>>> import cv2
>>> cv2.__version__
'3.4.3'
```


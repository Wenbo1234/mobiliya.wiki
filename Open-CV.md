1. 入门 linux install open cv
https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html
step1
[compiler] sudo apt-get install build-essential
[required] sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
[optional] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev

step2  //找国内镜像下载，否则比较慢
Getting the Latest Stable OpenCV Version

step3
Building OpenCV from Source Using CMake

cd ~/opencv
mkdir build
cd build

cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
遇到的问题:
1. 需要手动下载
ippicv_2019_lnx_intel64_general_20180723.tgz

这个下载超级慢，有设么用呢？硬件加速？人脸识别？说法不统一啊，以后再完善。

下载超时怎么办呢？

1，下载　ippicv_2019_lnx_intel64_general_20180723.tgz

手动下载　 ippicv_2019_lnx_intel64_general_20180723.tgz

参考下载地址（希望各位积分多的尽量 csdn 支持，整理不易）：

csdn 地址下载(1 积分)：https://download.csdn.net/download/ordream/10797348

百度网盘(免费)：链接: https://pan.baidu.com/s/1eyG7mqKLY6CvUQdh7CbUgA 提取码: 1miu 
 ———————————————— 
版权声明：本文为CSDN博主「orDream」的原创文章，遵循CC 4.0 by-sa版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/orDream/article/details/84311697
2.
OpenCV编译时提示错误“ Built target libprotobuf”

　　cmake增加一个选项：
       -D ENABLE_CXX11=1
　　这样也有可能编译不过去．这个时候要看看具体是哪里出错了，解决了就通过了．


成功log：
1.安装opencv 3.4版本
2.编译demo，需要用到下面参数；
编译需要用到g++ topcv.cpp -o topcv `pkg-config opencv --cflags --libs`

3.运行时候：
error while loading shared libraries: libopencv_highgui.so.3.0: cannot open shared object file

解决方法：

（1）ldd dlsd查看缺少哪些库：
（2）locate libopencv_imgcodecs.so.3.0

查找这个库的所在目录，发现在/usr/local/opencv-3.0.0/目录下
3）在/etc/ld.so.conf.d目录中新建一个xxx.conf文件

并在其内容中写入刚才找到的库的路径：

例如vim /etc/ld.so.conf.d/opencv.conf

添加：

/usr/local/lib

/usr/local/opencv-3.0.0/lib

（注意，编辑此文件需要su权限）

保存后执行：

ldconfig

（4)重新运行./dlsd 正常运行
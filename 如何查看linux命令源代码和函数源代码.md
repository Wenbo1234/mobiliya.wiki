转
如何查看linux命令源代码和函数源代码
2016年08月06日 17:10:53 jobbofhe 阅读数 2442
用linux一段时间了，有时候想看看ls、cat、more等命令的源代码，在下载的内核源码中用cscope没能找到，在网上搜索了一下，将方 法总结如下：

以搜索ls命令源码为例，先搜索命令所在包，命令如下：
[Java] view plain copy
lpj@lpj-linux:~$ which ls  
/bin/ls  
用命令搜索该软件所在包，代码如下：
[Java] view plain copy
lpj@lpj-linux:~$ dpkg -S /bin/ls  
coreutils: /bin/ls  
从上一步中可以知道ls命令的实现在包coreutils中，用apt安装(说安装有些歧义，主要是区分apt-get -d)该包的源代码然后解压，代码如下：
[Java] view plain copy
sudo apt-get source coreutils  
cd /usr/src/coreutils-XXX #XXX表示版本号  
sudo tar zxvf coreutils-XXX.tar.gz  


或者只下载源码，然后手动打补丁再解压，代码如下：
[Java] view plain copy
sudo apt-get -d source coreutils  
cd /usr/src  
tar zxvf coreutils-XXX.tar.gz  
gzip -d coreutils-XXX.diff.gz #这一步会生成coreutils-XXX.diff文件  
patch -p0 < coreutils-XXX.diff  
cd coreutils-XXX  
tar zxvf coreutils-XXX.tar.gz  
OK，这几步执行完后，就可以进入/usr/src/coreutils-XXX/coreutils-XXX/src中查看各命令对应的源代码了



C程序库内的函数源代码怎么看?

google搜索：glibc-2.17.tar.bz2，第一个链接就可以打开，然后点击下载glibc库，里面有源代码。自己对着头文件找相应的函数即可了。
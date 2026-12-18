011安装vmtools

作用：方便在Windows下管理vm虚拟机，设置Windows和CentOS的共享文件夹。

步骤：

    弹出光驱
    install VMware Toools，在桌面会弹出一个VMware Tools光盘
    centos会出现一个vm的安装包，xx.tar.zz
    拷贝到/opt
    使用解压命令tar，得到一个安装文件；使用解压命令tar，解压成功的文件放到/opt目录下
    进入vm解压的目录，opt目录下cd wmware。。。
    ./vmware-install.pl
    全部使用默认设置即可，回车xN

注意：安装vmtools需要有gcc
![安装vmtools](images/1.png)

为了让我尽快的熟悉linux操作，boss让我照着lfs参考文档构建自己的lfs。因为是linux小白，对linux的基本操作都不知道，在熟悉了一下linux基本文件操作后，准备开工了。下面介绍一下我构建第一个lfs的过程

# 宿主系统的创建
一开始准备直接用公司的电脑linux系统当宿主系统的，不过过程中电脑特别卡，虚的不行，怕把公司电脑搞坏了，就选择用自己电脑了。

因为自己的电脑是win7系统，所以装了个虚拟机，我用的版本是VMware 10；根据文档教程去官网下了lfs的livecd镜像文件，其中的过程也是一波三折。

一开始下的[lfslivecd-x86-6.3-r2145.iso](ftp://ftp.osuosl.org/pub/lfs-livecd/lfslivecd-x86-6.3-r2145.iso)

下完之后也没检查就直接弄上虚拟机了，结果开机后连lfs界面都没出现，一直卡在命令行那儿。找了找原因发现文件大小不对啊，633M的东西只下了620M，用md5校验比对一下果然不对（linux下可以直接使用md5校验，命令为：md5sum 文件路径/文件名），只好重新下。最后成功下了一个，再次红红火火恍恍惚惚的去装，然后又不对，界面提示“unknown keyword in config file”,google搜了一下，有的说需要改config文件里的一个东西，自己去试了一下并没用。找了下自己电脑和网上教程的区别，发现我是64位的，安的是32位的，结果又去下了个64位的，再试，终于成功。
# 创建新分区
因为用的是livecd，直接创建分区就行。这里分了两个区，一个是大约512M的交换分区（编译的时候内存不一定够用，所以加个交换空间用来存放不常用到的数据），剩下的空间就都分给主分区。

此处用到的命令：
cfdisk：用来分区（因为我虚拟机装的时候选择的是ide，所以分区名字是hda1和hda2）

mkswap /dev/hda1：用来将磁盘分区格式化为交换分区

mkfs.xfs /dev/hda2：用来将磁盘分区格式化为Xfs格式，创建文件系统
# 挂载新分区
export LFS=/mnt/lfs：选定挂载点并指定给LFS的环境变量

mkdir -pv $LFS:创建挂载点

mount /dev/hda2 $LFS：将LFS文件系统挂载到该挂载点
# 创建目录并建立用户环境
## 创建一个工作目录来解压和编译源码包
mkdir -v $LFS/sources：创立存放源码的目录

chmod -v a+wd $LFS/sources：将目录属性设为1777，任何人都可对其进行读写
## 创建工具链目录
mkdir -v $LFS/tools

ln -sv $LFS/tools / ：如果之后输出`/tools’ -> `/mnt/lfs/tools’则是正确的
## 创建lfs用户
groupadd lfs

useradd -s /bin/bash -g lfs -m -k /dev/null lfs
其中，-s /bin/bash 指定 bash 作为 lfs 用户的默认 shell

-g lfs 这个选项将 lfs 用户添加到 lfs 组

-m 为 lfs 用户创建 home 目录

-k /dev/null 这个参数通过修改输入位置为特殊的空设备来防止从框架目录(默认是 /etc/skel)拷贝文件

passwd lfs：设置lfs的密码，此处直接回车设为空

chown -v lfs $LFS/tools

chown -v lfs $LFS/sources：将tools和sources目录的用户改为lfs

su - lfs：登录到lfs用户
## 建立lfs用户环境
cat > ~/.bash_profile << "EOF"

exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash

EOF：创建登录shell启动文件

cat > ~/.bashrc << "EOF"

set +h

umask 022

LFS=/mnt/lfs

LC_ALL=POSIX

PATH=/tools/bin:/bin:/usr/bin

export LFS LC_ALL PATH

EOF

set +h 命令关闭 bash 的 hash 功能，通过关闭 hash 功能，当要运行程序的时候，shell 将总是搜索 PATH 里的目录，这样新工具一编译好，shell 就可以在 $LFS/tools 目录里找到，而不是执行所记忆的其它地方的旧版本程序。

umask 022将用户文件创建掩码(umask)设为 022 ，使得新创建的文件和目录只有所有者可写，其他用户只能读取和运行

在PATH中通过把 /tools/bin 放在 PATH 的最前面，首先查找/tools/bin下是否有需要的命令，如果没有再到/bin和/usr/bin下找，然后用/bin或/usr/bin下面的命令来帮助生成需要的命令并放在/tools/bin下，这样此消彼涨，最终可完成一个自给自足的工具链。

source ~/.bash_profile：导入刚刚创建的profile文件
# 工具链的制作


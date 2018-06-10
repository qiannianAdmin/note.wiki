一、linux下检查一个软件是否被安装(通过rpm查看)
 1、rpm查找
    1、检查一个软件是否被安装，以mysql为例
     rpm -qa | grep mysql 
    2、如果已经安装了mysql,可以使用rpm -ql列出软件包安装的文件
     rpm -ql mysql-libs-5.7.0-x86-> 64
    3、综合上述以上的问题，可以直接使用  rpm -qal |grep mysql 查看mysql所有安装包的文件存储位置
 
 2、yum查找
      yum search mysql
 3、除了根据软件包来找文件位置之外，最常用的就是通过find查找某个关键字比如mysql所有包含mysql服务的文件路径
      find / -name mysql
 4、Which查找命令，Which命令是通过 PATH环境变量查找可执行文件路径，用于查找指向这个命令所在的文件夹
     which mysql
 5、Whereis命令和find类似，不过不同的是whereis是通过本地架构好的数据库索引查找会比较快。如果没有更新到数据库里面的文件或命令则无法查找到信息
     whereis mysql

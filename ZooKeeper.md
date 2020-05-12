一、单机模式
===

1. 下载地址：https://zookeeper.apache.org/releases.html   
1. 在根目录新建data和dataLog文件夹  
1. 打开conf目录，复制zoo_sample.cfg重命名为zoo.cfg  
1. 修改zoo.cfg文件中属性dataDir和dataLogDir为刚创建的data和dataLog文件夹路径  
1. 打开bin目录，双击zkServer.cmd，启动zookeeper  

二、伪集群模式
===

1. 复制当前zookeeper文件夹2份，重命名为zookeeper-version-1，zookeeper-version-2，zookeeper-version-3
2. 打开zookeeper-version-1的conf目录，修改zoo.cfg
3. 新增如下内容
```
   dataDir=D:\zookeeper-version-1\\data
   dataLogDir=D:\\zookeeper-version-1\\log
   clientPort=2181
   server.1=127.0.0.1:8281:7271
   server.2=127.0.0.1:8282:7272
   server.3=127.0.0.1:8283:7273
```
4. 打开zookeeper-version-1对应的data目录，新增myid文件，写入对应版本数字1，标识是第几个server
5. 重复2、3、4步骤，配置zookeeper-version-2和zookeeper-version-3，clientPort分别为2182和2183
6. 分别启动三个zookeeper

三、集群模式
===

1. 配置方式同【伪集群模式】，区别内容如下：  
```
   dataDir=D:\zookeeper-version-1\\data  
   dataLogDir=D:\\zookeeper-version-1\\log  
   clientPort=2181  
   server.21=192.168.0.1:8280:7270
   server.22=192.168.0.2:8280:7270
   server.23=192.168.0.3:8280:7270
```
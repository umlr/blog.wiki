# 准备工作
先新建一台虚拟机，待配置好基本通用的配置信息后，再克隆出两台来。  
系统采用Ubuntu16.04 64位，内存为4G，虚拟机网络适配器选择NAT模式，系统用户名设置为hadoop。  
各个软件的版本如下：  
- jdk1.8.0_191
- scala-2.12.8
- hadoop-2.7.7
- spark-2.4.0-bin-hadoop2.7  
下载的软件均解压到/home/hadoop/software目录中  
# 1、首先搭建Java环境
将下载的安装包解压到一个自己指定的目录。  
`tar -zxvf jdk-8u191-linux-x64.tar.gz -C ~/software`
然后修改环境变量文件 `sudo vim /etc/profile` ，在末尾添加：  
```
export JAVA_HOME=/home/hadoop/software/jdk1.8.0_191
export JRE_HOME=/home/hadoop/software/jdk1.8.0_191/jre
export PATH=$JAVA_HOME/bin:$JAVA_HOME/jre/bin:$PATH
export CLASSPATH=$CLASSPATH:.:$JAVA_HOME/lib:$JAVA_HOME/jre/lib
```
保存关闭后，`source /etc/profile`，使修改生效。  
然后可以验证Java是否生效，`java -version`。  
# 2、搭建Scala环境
`tar -zxvf scala-2.12.8.tgz -C ~/software`  
然后修改环境变量文件 `sudo vim /etc/profile` ，在末尾添加：  
```
export SCALA_HOME=/home/hadoop/software/scala-2.12.8
export PATH=$PATH:$SCALA_HOME/bin
```
保存关闭后，`source /etc/profile`，使修改生效。  
最后`scala -version`，看看版本。  
# 3、修改计算机环境
这里使用1台master，2台slave的结构。  
搭建虚拟机集群，一般是在一台上把全部配置好了，然后再克隆出两台来，再去修改一小部分配置，集群就能够用的起来了。  
在master节点上，为了方便，先把此台主机的名字改为master：`sudo vim /etc/hostname`,将里面的主机名字改为master。  
## 网络配置准备
win10中查看VMnet8地址，为192.168.xxx.1。
本地连接设置共享，允许其他网络用户通过此计算机的Internet连接来连接  
在VMware workstation中设置VMnet8子网和网关，和前面得到的VMnet8保持一致，勾上使用本地DHCP服务将IP地址分配给虚拟机。  
## 修改hosts文件
`sudo vim /etc/hosts`  
增加三行  
192.168.xxx.128 master  
192.168.xxx.129 slave1  
192.168.xxx.130 slave2  
# 4、安装ssh服务
`sudo apt-get install openssh-serverSSH`  
具体的配置在克隆出两台虚拟slave后再配置。  
# 5、克隆主机
在配置完JAVA、Scala、hostname、hosts，并且安装SSH后，我们就算是搭建好最基本的所有集群里节点通用的配置了。  
然后在VMware里，克隆出两台slave出来。这样，VM里就应该有master、slave1、slave2三台主机了。  
克隆出的主机记得修改自己的hostname文件里主机名字以及本身IP地址(hosts文件不用修改了，因为是克隆的master的)，跟hosts文件里的主机名、IP地址要对应。  
修改完后，可以在每台主机里ping下其他主机，看看能不能连通。  
```
ping slave1
ping slave2 
``` 
# 6、配置master和slave  
开始配置ssh之前，先确保三台机器都装了ssh。输入`dpkg –list|grep ssh`查看安装的ssh。  
## 下面的操作在master机上操作
首先在master机上输入以下命令，生成master机的一对公钥和私钥：  
`ssh-keygen –t rsa –P ‘’ –f ~/.ssh/id_rsa`  
以下命令进入认证目录可以看到，id_rsa和id_rsa.pub这两个文件，就是我们刚刚生成的公钥和私钥。
```
cd .ssh
ls
```
然后，下面的命令将公钥加入到已认证的key中：  
`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`  
再次进入生成目录，可以看到多出authorized_keys这个文件：
```
cd .ssh
ls
```
然后输入`ssh localhost` 登录本机命令，第一次提示输入密码，输入`exit`退出，再次输入`ssh localhost`不用输入密码就可以登录本机成功，则本机ssh免密码登录已经成功。  
接下来开始配置slave1和slave2节点的ssh免密码登录，目的是让master主机可以不用密码登录到slave1和slave2主机。  
## 这一步分别在slave1和slave2主机上操作
将master主机上的id_rsa.pub复制到slave1主机上，命名为slave1_rsa.pub。slave2主机进行同样的操作。  
```
scp hadoop@master: ~/.ssh/id_rsa.pub ~/.ssh/slave1_rsa.pub
scp hadoop@master: ~/.ssh/id_rsa.pub ~/.ssh/slave2_rsa.pub
```
将从master得到的密钥加入到认证，slave2主机进行同样的操作。  
```
cat ~/.ssh/slave1_rsa.pub >> ~/.ssh/authorized_keys
cat ~/.ssh/slave2_rsa.pub >> ~/.ssh/authorized_keys
```
然后开始验证是不是已经可以进行ssh免密码登录。  
## 在master机上进行验证  
同样第一次需要密码，之后`exit`退出，再`ssh slave1`就不需要密码登录成功，在每台主机上，用ssh命令，检验下是否能免密码登录。  
```
ssh master
ssh slave1
ssh slave2
```  
在以上测试均成功地情况下，就可以安装Spark、Hadoop了。这里采用的基本思想也是只在master上配置，待配置成功后，再用ssh将其分发到各个节点上，就能正常启动了。  
# 7、安装hadoop
## 解压  
`tar -zxvf hadoop-2.7.7.tar.gz -C ~/software`  
进入hadoop配置目录~/software/hadoop-2.7.7/etc/hadoop，在此目录中，需要配置几个文件。
## 配置hadoop-env.sh
`sudo vim hadoop-env.sh`  
```
# The java implementation to use.
export JAVA_HOME=/home/hadoop/software/jdk1.8.0_191
```
## 配置yarn-env.sh
`sudo vim yarn-env.sh`
```
# some Java parameters
export JAVA_HOME=/home/hadoop/software/jdk1.8.0_191
```
## 配置slaves  
`sudo vim slaves`  
在这个文件里面加入作为slave的IP地址或者对应的hosts映射名字。
```
slave1
slave2
```
## 配置core-site.xml
`sudo vim core-site.xml`   
注意到底下的目录，如果软件内没有tmp，则自己创建。  
```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://master:9000/</value>
    </property>
    <property>
         <name>hadoop.tmp.dir</name>
         <value>file:/home/hadoop/software/hadoop-2.7.7/tmp</value>
    </property>
</configuration>
```  
## 配置hdfs-site.xml
`sudo vim hdfs-site.xml`  
注意到底下的目录，如果软件内没有/dfs/name以及/dfs/data，则自己创建。  
```
<configuration>
    <property>
        <name>dfs.namenode.secondary.http-address</name>
        <value>master:9001</value>
    </property>
    <property>
        <name>dfs.namenode.name.dir</name>
        <value>file:/home/hadoop/software/hadoop-2.7.7/dfs/name</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:/home/hadoop/software/hadoop-2.7.7/dfs/data</value>
    </property>
    <property>
        <name>dfs.replication</name>
        <value>3</value>
    </property>
</configuration>
```
## 配置mapred-site.xml
`sudo vim mapred-site.xml`
```
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```
## 配置yarn-site.xml
`sudo vim yarn-site.xml`
```
<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
        <value>org.apache.hadoop.mapred.ShuffleHandler</value>
    </property>
    <property>
        <name>yarn.resourcemanager.address</name>
        <value>master:8032</value>
    </property>
    <property>
        <name>yarn.resourcemanager.scheduler.address</name>
        <value>master:8030</value>
    </property>
    <property>
        <name>yarn.resourcemanager.resource-tracker.address</name>
        <value>master:8035</value>
    </property>
    <property>
        <name>yarn.resourcemanager.admin.address</name>
        <value>master:8033</value>
    </property>
    <property>
        <name>yarn.resourcemanager.webapp.address</name>
        <value>master:8088</value>
    </property>
</configuration>
```
## 分发文件夹给所有slave
最后就可以将配置好的hadoop-2.7.7文件夹分发给所有slave了。  
```
scp -r ~/software/hadoop-2.7.7 hadoop@slave1:~/software/
scp -r ~/software/hadoop-2.7.7 hadoop@slave2:~/software/
```
## 启动hadoop
cd到hadoop主目录。然后先格式化namenode，然后再启动。  
```
bin/hadoop namenode -format
sbin/start-all.sh
```
## 用jps命令查看hadoop进程
在master上应该有SecondaryNameNode、NameNode、ResourceManager、Jps。  
在slave1与slave2上应该有NodeManager、Jps、DataNode。  
并且，在master节点，浏览器输入 master：8088 能够访问hadoop管理界面，并看到slaves的存在。  
## 注意
hadoop通过`bin/hadoop namenode –format`，`sbin/start-all.sh`两个命令重新启动后，通过jps命令发现两个slave上都没有datanode，而master上正常。  
解决方法：停止服务，停止spark的和hadoop的，有stop-all.sh。找到哪台slave的datanode没有，于是删除该台slave下data目录，data目录即是在hdfs-site.xml文件中配置的dfs.data.dir目录（即hadoop下dfs/data这个目录），然后`rm -r data`,再`mkdir data`，然后`bin/hadoop namenode –format`，然后再重启hadoop集群，即可。  
# 8、安装spark
## 解压
`tar -zxvf spark-2.4.0-bin-hadoop2.7.tgz -C ~/software`
## 修改配置文件
进入到Spark配置目录，~/software/spark-2.4.0-bin-hadoop2.7/conf，在此目录下，可以看到很多配置文件。但是很多文件都是以template结尾的，这是因为spark给我们提供的模板配置文件，我们可以拷贝一份，然后将.template给去掉，变成真正的配置文件后再编辑。  
`sudo vim spark-env.sh`  
```
export SCALA_HOME=/home/hadoop/software/scala-2.12.8
export JAVA_HOME=/home/hadoop/software/jdk1.8.0_191
export HADOOP_HOME=/home/hadoop/software/hadoop-2.7.7
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
SPARK_MASTER_IP=master
SPARK_LOCAL_DIRS=/home/hadoop/software/spark-2.4.0-bin-hadoop2.7
SPARK_DRIVER_MEMORY=512M
```
`sudo vim slaves`，在这个文件里把slaves的hosts里的映射名添加进去。  
```
slave1
slave2
```
## 分发文件夹给所有slave
最后就可以将配置好的spark-2.4.0-bin-hadoop2.7文件夹分发给所有slave了。  
```
scp -r ~/software/spark-2.4.0-bin-hadoop2.7 hadoop@slave1:~/software/
scp -r ~/software/spark-2.4.0-bin-hadoop2.7 hadoop@slave2:~/software/
```
## 启动Spark
cd到spark主目录，然后`sbin/start-all.sh`。  
## 验证
如果启动成功，那么用jps命令可以看到：  
在master节点上有Master进程， 在slaves有Worker进程。   
同样的，在master节点，浏览器输入 master：8080 能够访问spark管理界面，并看到slaves的存在。  
## 提交任务到集群
spark使用spark-submit 进行提交程序，这个文件接收各种参数。   
例如，我们要提交一个任务，并且让YARN来调度资源，那么我们可以用以下命令  
`./bin/spark-submit --master yarn pi.py`
如果在没有安装YARN的集群上，可以使用spark自带的集群管理器，可以用以下命令：  
`./bin/spark-submit --master spark://master:7077 pi.py`
















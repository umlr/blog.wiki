# 操作系统及各组件版本
- centos-7-x86_64  
- java8（官方建议使用oracle的jdk,而不是openjdk）  
- elasticsearch-6.2.4  
- kibana-6.2.4  
- logstash-6.2.4  
# 禁用selinux
`[root@localhost ~]# vim /etc/sysconfig/selinux`  
把 SELINUX=enforcing 改为 SELINUX=disabled(具体原因不清楚)  
# 一、安装java
## 1、下载Java jdk文件
[jdk8链接](https://www.oracle.com/technetwork/java/javase/downloads/java-archive-javase8-2177648.html) ，尝试java11未成功  
## 2、安装jdk
如果系统事先安装了OpenJDK，需要先卸载OpenJDK；  
`rpm -qa | grep` 包名，来查看有没有安装这个包  
```
[root@localhost ~]# rpm -qa|grep java
[root@localhost ~]# rpm -qa|grep jdk
```  
并使用`rpm -e --nodeps` 包名，来卸载包，带.noarch的包不需要卸载  
```
[root@localhost ~]# cd /home/doe/下载
[root@localhost 下载]# rpm -ivh jdk-8u191-linux-x64.rpm 
```  
## 3、查看java是否安装成功  
```
[root@localhost 下载]# java -version  
java version "1.8.0_191"  
Java(TM) SE Runtime Environment (build 1.8.0_191-b12)  
Java HotSpot(TM) 64-Bit Server VM (build 25.191-b12, mixed mode)  
```  
# 二、安装elasticsearch
## 1、安装
- 导入秘钥  
`[root@localhost ~]# rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`  
- 下载  
`[root@localhost ~]# wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.2.4.rpm`  
- 安装  
`[root@localhost ~]# rpm -ivh elasticsearch-6.2.4.rpm`  
## 2、修改配置文件
`[root@localhost ~]# vim /etc/elasticsearch/elasticsearch.yml`  
```
cluster.name: st1-log
node.name: st1-log1st
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 192.168.xxx.192
http.port: 9200  
```  
```
[root@localhost ~]# systemctl daemon-reload
[root@localhost ~]# systemctl enable elasticsearch
[root@localhost ~]# systemctl start elasticsearch
[root@localhost ~]# netstat -plntu
```  
## 3、验证elasticsearch是否正常工作
`[root@localhost ~]# curl 192.168.xxx.192:9200`
# 三、安装logstash
## 1、安装
```
[root@localhost ~]# wget https://artifacts.elastic.co/downloads/logstash/logstash-6.2.4.rpm
[root@localhost ~]# rpm -ivh logstash-6.2.4.rpm
```
## 2、logstash有两种配置文件
一种是定义启动和执行选项的配置文件。  
- /etc/logstash/jvm.options   
- /etc/logstash/log4j2.properties  
- /etc/logstash/logstash.yml  
- /etc/logstash/pipelines.yml  
- /etc/logstash/startup.options  
一种是处理日志的管道配置文件。如果你是使用yum/rpm安装的话，你的管道配置文件位于/etc/logstash/conf.d目录，文件以.conf结尾，如messages.conf，nginx.conf，zabbix.conf。  
## 3、修改/etc/logstash/logstash.yml
`[root@localhost ~]# vim /etc/logstash/logstash.yml`
```
node.name: st1-log1st
path.data: /var/lib/logstash
path.config: /etc/logstash/conf.d
path.logs: /var/log/logstash
```  
## 4、配置logstash收集messages日志，并过滤后存储到es
`[root@localhost ~]# vim /etc/logstash/conf.d/messages.conf`
```
input {
    file {
        path => "/var/log/messages"	
        type => "systemlog"	      	
   	  start_position => "beginning" 
   	  stat_interval => "2"  
    }
}
output {
    elasticsearch {
        hosts => ["192.168.xxx.192:9200"]   
        index => "messages-%{+YYYY.MM.dd}"  
 
   }
}
```  
验证配置文件是否有误  
`[root@localhost ~]# /usr/share/logstash/bin/logstash -f conf.d/messages.conf -t`
## 5、启动logstash，开始日志收集
```
[root@localhost ~]# systemctl start logstash.service
[root@localhost ~]# systemctl enable logstash.service
```
## 6、查看es后台，发现日志数据已收集到
# 四、安装kibana
## 1、安装
```
[root@localhost ~]# wget https://artifacts.elastic.co/downloads/kibana/kibana-6.2.4-x86_64.rpm
[root@localhost ~]# rpm -ivh kibana-6.2.4-x86_64.rpm
```
## 2、修改配置文件
`[root@localhost ~]# vim /etc/kibana/kibana.yml`  
```
server.port: 5601
server.host: "192.168.xxx.192"
elasticsearch.url: "http://192.168.xxx.192:9200"
```
## 3、启动
```
[root@localhost ~]# systemctl enable kibana
[root@localhost ~]# systemctl start kibana
```  
访问：http://192.168.xxx.192:5601    
## 4、把/etc/logstash/conf.d/中定义的日志管道配置文件名字填入框中，进行索引匹配。
# 五、安装filebeat
## 1、安装
```
[root@localhost ~]# wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.2.4-x86_64.rpm
[root@localhost ~]# rpm -ivh filebeat-6.2.4-x86_64.rpm 
```  
## 2、配置filebeat收集es集群日志到es
`[root@localhost ~]# vim /etc/filebeat/filebeat.yml`
```
filebeat.inputs:
- type: log
  paths:
    - /var/log/elasticsearch/install-test.log

output.elasticsearch:
  hosts: ["192.168.xxx.192:9200"]
```  
## 3、启动filebeat，开始收集
`[root@localhost ~]# systemctl start filebeat`
## 4、验证
```
[root@localhost ~]# curl http://192.168.xxx.192:9200/_cat/indices?v 
health status index uuid pri rep docs.count docs.deleted store.size pri.store.size
```
# 六、配置filebeat收集日志，logstash过滤日志
由于 Logstash直接收集日志比较消耗 CPU 和内存资源，所以现在一般由filebeat代替logstash的日志收集功能  
`[root@localhost ~]# vim /etc/filebeat/filebeat.yml`  
```
filebeat.inputs: 
- type: log 
  paths:
    - /var/log/elasticsearch/install-test.log 
  fields:
    log_type: syslog 

output.logstash: 
  hosts: ["192.168.xxx.192:10515"]
```  
`[root@localhost ~]# vim /etc/logstash/conf.d/filebeat-logstash.conf`  
```
input {
 beats {
   port => 10515
  }
}
filter {
  if [type] == "syslog" {
    grok {
      match => { "message" => "%{SYSLOGTIMESTAMP:syslog_timestamp} %{SYSLOGHOST:syslog_hostname} %{DATA:syslog_program}(?:\[%{POSINT:syslog_pid}\])?: %{GREEDYDATA:syslog_message}" }
      add_field => [ "received_at", "%{@timestamp}" ]
      add_field => [ "received_from", "%{host}" ]
    }
    syslog_pri { }
    date {
      match => [ "syslog_timestamp", "MMM  d HH:mm:ss", "MMM dd HH:mm:ss" ]
    }
  }
}
output {
 elasticsearch {
  hosts => [ "192.168.xxx.192:9200" ]
    index => "%{[@metadata][beat]}-%{+YYYY.MM.dd}"
  }
}
```
查看是否收集到es  
```
[root@localhost ~]# curl http://192.168.xxx.192:9200/_cat/indices?v
health status index uuid pri rep docs.count docs.deleted store.size pri.store.size
```  
# 参考：
[单机环境ELK安装](https://blog.csdn.net/fanren224/article/details/79888986)  
[在 CentOS7 安装 ELK](https://www.cnblogs.com/cheesebar/p/9126171.html)  





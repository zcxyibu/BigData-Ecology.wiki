### 端口
hdfs 9020  
yarn 8088     
kafka 9092  
mysql 3306      
impala 21050  
zookeeper  2181  
redis 6379  
nacos 8848   
gateway 9000  

***

### 重启大数据组件
**mysql**\
nohup bin/mysqld_safe --defaults-file=/home/rhino/mysql-5.6.25-linux-x86_64/my.cnf  --user=rhino &\
/home/rhino/mysql-5.6.25-linux-x86_64/bin/mysql -h0 -urhino -prhino\
**zookeeper**\
zkServer.sh start\
zkServer.sh status\
jps(QuorumPeerMain)\
**hdfs**\
start-dfs.sh\
http://ip:50070/\
jps(DataNode  SecondaryNameNode NameNode)\
**impala**\
~/impala/sbin/start-catalogd.sh\
~/impala/sbin/start-statestored.sh\
~/impala/sbin/start-impalad.sh -state_store_host=10.45.150.123 -catalog_service_host=10.45.150.123\
ps -ef | grep statestored | grep -v grep; ps -ef | grep catalogd | grep -v grep\
ps -ef | grep impalad| grep -v grep\
**yarn**\
start-yarn.sh\
yarn-daemon.sh start resourcemanager\
http://ip:8088/cluster/nodes\
jps(ResourceManager)\
**kafka**\
bin/kafka-server-start.sh -daemon config/server.properties \
ps -ef | grep kafka| grep -v grep\
bin/kafka-console-producer.sh --broker-list ip:port --topic test\
bin/kafka-console-consumer.sh --bootstrap-server owls01:9092,owls02:9092,owls03:9092 --topic test  --from-beginning\
**redis**\
redis-server /home/rhino/redis/conf/redis.conf\
redis-cli -h  10.45.150.123\

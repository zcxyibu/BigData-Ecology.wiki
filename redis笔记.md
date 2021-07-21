### 启动服务端   
redis-server /home/rhino/redis/conf/redis.conf
### 启动客户端   
redis-cli -h 162.168.2.61
### 停止redis服务    
redis-cli shutdown
### 连接redis    
redis-cli -h 162.168.2.61
### 集群状态
redis-cli -h ip -p 6379 -a password cluster info
### 集群节点信息
redis-cli -h ip -p 6379 -a password cluster nodes
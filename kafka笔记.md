bin/kafka-server-start.sh -daemon config/server.properties 启动\
bin/kafka-server-stop.sh 停止
### topic列表
bin/kafka-topics.sh --zookeeper ip:2181 --list
### topic详情
bin/kafka-topics.sh --zookeeper ip:2181 --topic xxx --describe
### 生产
bin/kafka-console-producer.sh --broker-list ip:port --topic test
### 消费
bin/kafka-console-consumer.sh --bootstrap-server ip:port --topic test  --from-beginning
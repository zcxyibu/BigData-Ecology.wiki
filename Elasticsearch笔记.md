### 解决问题
curl 10.45.150.20:9200/_cat/nodes|grep 95.95.95.33  查看实例是否正常\
curl 95.95.95.32:9200/_cluster/health?pretty  查看健康状态\
拉起：elastic用户\
cd /home/elastic/elasticsearch\
export ES_PATH_CONF=/home/elastic/elasticsearch/config-slave1\
bin/elasticsearch -d\
tailf logs1/elasticsearch.log\
echo 359666 > /var/run/elasticsearch/1.pid
### 其它常用命令
curl 95.95.95.32:9200/_cat/indices|grep red    查看索引状态\
curl -XPOST 95.95.95.32:9200/zxsk_wg_demo_20200825_wg_dfx_total/_close    关闭索引\
curl rhino033:9200/_cluster/settings?pretty  返回集群级别的设置\
curl rhino033:9200/_cat/shards/zxsk_wg_20210520_wg_dfx_total|grep 95.95.95.33|grep 'p STARTED'|wc -l   主分片\
curl rhino033:9200/_cat/shards/zxsk_wg_20210520_wg_dfx_total|grep 95.95.95.33|grep 'r STARTED'|wc -l   副分片\
curl -XPUT 'rhino033:9200/zxsk_wg_20210520_wg_dfx_total/_settings' -H 'Content-Type: application/json'  -d '{ "index.routing.allocation. total_shards_per_node": "4" }'   均衡分片\
curl http://32.7.1.23:9200/_cluster/allocation/explain 返回集群中分片分配的解释 \
curl 10.45.150.102:9200/_cat/indices?v  查看索引\
curl 10.45.150.102:9200/entity_label/_mapping?pretty 查看字段\
curl rhino102:9200/entity_label/_search?pretty 查询插入的数据\
curl -XGET  http://10.45.150.102:9200/entity_label/_search?q=e_id:"300015" 数据筛选\
curl rhino102:9200/entity_label/_count?pretty 插入数据的总条数\
curl -XDELETE http://10.45.150.104:9200/index0805 删除索引
### 结构
索引名|条件|刷新秒数|分词器|分片数（随机切成n份存储）|副本|mapping(字段1，字段2....)\
curl -XPUT '10.45.150.102:9200/entity_label?pretty'  -H 'Content-Type: application/json' -d'{\
` "mappings" : {`  
 `"entity_label" : {`  
        `"properties" : {`  
          `"app_name" : {`  
            `"type" : "text"`  
          `},`  
          `"behavior_label" : {`  
            `"type" : "text"`  
          `},`  
          `"e_id" : {`  
            `"type" : "keyword"`  
          `}`  
        `}`  
      `}`  
    `}`  
`}'`  
mstance_num 一台机器的进程数\
disovery_zen_minnium_master_nodes  =master个数/2+1  最少有多少个master正常集群才对外正常 防止脑裂\
di(数据节点数)=磁盘大小/2/内存大小  256g/2/26g=4.9  这台机器最多能有4个di\
分片数<=磁盘数总和\
![](https://github.com/zcxyibu/BigData-Ecology/blob/81722afa93685d8b4fbb9a7c7e93545cabc36d9e/images/es1.jpg)
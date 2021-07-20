### 启动
~/spark/sbin/start-thriftserver.sh --master yarn-client --executor-memory 4g --executor-cores 4 --queue default   --hiveconf hive.server2.thrift.port=10002
### 连接
beeline -u "jdbc:hive2://10.45.150.105:10002/"
### 建表
```
DROP TABLE IF EXISTS "shark"."shark_operator_result";
CREATE TABLE "shark"."shark_operator_result" (
"process_def_id" varchar(50) COLLATE "default",
"process_ins_id" varchar(255) COLLATE "default",
"operator_id" varchar(50) COLLATE "default",
"operator_json" text COLLATE "default",
"result" int4,
"start_time" timestamp(6),
"end_time" timestamp(6)
)
WITH (OIDS=FALSE)
CREATE INDEX "shark_operator_result_time_index" ON "shark"."shark_operator_result" USING btree (start_time);
```
hdfs haadmin -getServiceState nn2\
hdfs haadmin -transitionToActive --forcemanual nn1\
yarn rmadmin -getServiceState rm2\
yarn rmadmin -transitionToActive --forcemanual rm1\
退出安全模式  bin/hdfs dfsadmin -safemode leave\
计算pi  hadoop jar /usr/hdp/2.6.3.0-235/hadoop-mapreducehadoop-mapreduce-examples.jar pi -Dmapreduce.job.queuename=root.spark-max 100 10\

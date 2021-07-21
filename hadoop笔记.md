hdfs haadmin -getServiceState nn2\
hdfs haadmin -transitionToActive --forcemanual nn1\
yarn rmadmin -getServiceState rm2\
yarn rmadmin -transitionToActive --forcemanual rm1\
bin/hdfs dfsadmin -safemode leave 退出安全模式\

### 启动
~/impala/sbin/start-statestored.sh\
~/impala/sbin/start-catalogd.sh\
~/impala/sbin/start-impalad.sh -state_store_host=10.45.150.107 -catalog_service_host=10.45.150.107
### 停止
~/impala/sbin/stop-statestored.sh\
~/impala/sbin/stop-catalogd.sh\
~/impala/sbin/stop-impalad.sh
### 查看进程
ps -ef | grep impalad| grep -v grep\
ps -ef | grep statestored | grep -v grep; ps -ef | grep catalogd | grep -v grep
### 进入交互
/home/rhino/impala-2.12.0/sbin/impala-shell.sh
### url
impalad的管理页面      http://ip:25000/  
statestored的管理页面  http://ip:25010/\
### 命令
删除impala分区的数据 alter table original.trs_dpi drop partition (day='20190901'，min=48);\
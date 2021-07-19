### 启动数据库脚本
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile start
### 关闭数据库脚本
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile stop
### 重启数据库脚本
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile restart
### 查看数据库状态脚本
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile status
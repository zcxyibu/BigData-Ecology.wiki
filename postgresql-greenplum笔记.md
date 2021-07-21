### postgresql
启动数据库脚本  
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile start  
关闭数据库脚本  
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile stop  
重启数据库脚本  
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile restart  
查看数据库状态脚本  
/home/pgsql/pgsql/bin/pg_ctl -D /data01/data -l logfile status


***
### greenplum  
登录  psql -d postgres -h 10.168.1.128  -p 5432  
启动 gpstart –a  
温柔型关闭  gpstop  -a –M fast;  
粗暴型关闭，较为常用  gpstop  -a -M immediate;  
重启  gpstop -r -a -M immediate;  


***
### 命令
psql    --进入数据库   
\list    --查询库  
\c test  --进入库  
\d  --查询表  
\l  --列举数据库，相当于mysql的show databases  
\dt 列举表，相当于mysql的show tables  
\du  查看所有用户  
\encoding  字元编码名称   
\q 退出 psql

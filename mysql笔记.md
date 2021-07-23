### 初始化
scripts/mysql_install_db --defaults-file=/home/rhino/mysql-5.6.25-linux-x86_64/my.cnf --datadir=/home/rhino/mysql-5.6.25-linux-x86_64/mydata --basedir=/home/rhino/mysql-5.6.25-linux-x86_64
### 启动
nohup bin/mysqld_safe --defaults-file=/home/rhino/mysql-5.6.25-linux-x86_64/my.cnf  --user=rhino &
### 登录
bin/mysql -h0 -urhino -prhino -P3306
bin/mysql --socket=/home/rhino/mysql-5.7.27-aarch64/mydata/tmp/mysql.sock -urhino -prhino@34#$
### 当前时间的减30天，返回前19位
select left(DATE_SUB(NOW(),INTERVAL 30 DAY),19)  
### 创建rhino用户
`CREATE USER 'rhino'@'%' IDENTIFIED BY 'rhino@34#$';`\
`GRANT ALL PRIVILEGES ON *.* TO 'rhino'@'%' IDENTIFIED BY 'rhino@34#$' WITH GRANT OPTION;`\
`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root@34#$' WITH GRANT OPTION;`\
`delete from mysql.user where user='';`\
`flush privileges;`
### python调用mysql
![](https://github.com/zcxyibu/BigData-Ecology/blob/5e2e5e8a41fe74a460fd0d55bd5445309b43c5c2/images/mysql1.png)\
### 修改字符集  
alter database hive_rhino character set latin1;
### 查询某个字段
> SELECT  
> 	 DISTINCT SUBSTRING(a.AttraValue,LOCATE('"dbName":"oceanautifraud"',a.AttraValue)-2,40)  
> FROM  
> 	dme_task_form_prop a;   
### 替换字段里的值
> UPDATE dme_task_form_prop a,  
> dme_task_form b  
> SET a.AttraValue = REPLACE (  
> a.AttraValue,  
> '"dbName":"oceanautifraud"',  
> '"dbName":"oceanautifraud_ceshi"'  
> )  
> WHERE  
> a.FormID = b.FormID  
### 导出数据和表结构
mysqldump -u用户名 -p密码 数据库名 > 数据库名.sql
### 导入
mysql>source /home/abc/abc.sql;
mysql -u用户名 -p密码 数据库名 < 数据库名.sql
### 修改表名
alter table oldname rename to newname;
### 修改列名
alter table tablename change old列名 new列名 char(2);
***
## mysql命令
### 一、SQL语句之增
`INSERT INTO 表名 VALUES (值1,....)`\
向student表中插入一个学生的数据\
`insert into student (num,name,sex,age)`\
`values(140010，张三,男,23)`
### 二、SQL语句之删
`DELETE FROM 表名称 WHERE 列名称 = 值`\
删除student表中num=140011的这条数据。\
`delete from student where num=140011;`
### 三、SQL语句之改
`UPDATE 表名称 SET 列名称 = 新值 WHERE 列名称 = 某值`\
将num为140010的age值更改为21。\
`update student set age =21 where ID=140010;`
### 四、SQL语句之查
`SELECT 列名称 FROM 表名称`\
`SELECT * FROM 表名称`\
在查询语句前加explain可查看查询详情

***
### 索引
显示索引  show index from 表名\
加索引  alter table 表名 add index 索引名(列名)\
        create index 索引名 on 表名(列名)\
删除索引  drop index 索引名 on 表名

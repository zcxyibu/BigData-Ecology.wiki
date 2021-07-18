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
`SELECT * FROM 表名称`
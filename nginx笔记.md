### url
http://ip:7009
### 数据处理状态
netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
### 常用命令
nginx -s quit 停\
./nginx  启
Instagram团队开发的一款基于MONITOR命令的Redis查询分析工具
可以分析出最常用的命令，访问最频繁的键等信息！
示例：
#redis-cli MONITOR|head -n <要分析的命令数> | ./redis-faina.py
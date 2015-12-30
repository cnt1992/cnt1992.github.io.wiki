**1. warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory**

在使用Mac连接服务器时偶尔出现`warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory`问题，解决方法如下：
```bash
> sudo vi /etc/ssh_config
> 输入超级管理员密码
// 找到下面一行，并且注释掉(#)
# SendEnv LANG LC_*
```
重启终端即可。

**2.mysql报“ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)”**

直接通过`mysql.server start`启动`Mysql`服务器即可。
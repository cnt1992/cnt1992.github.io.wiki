## warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory
在使用Mac连接服务器时偶尔出现`warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory`问题，解决方法如下：
```bash
> sudo vi /etc/ssh_config
> 输入超级管理员密码
// 找到下面一行，并且注释掉(#)
# SendEnv LANG LC_*
```
重启终端即可。

## mysql报“ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)”
直接通过`mysql.server start`启动`Mysql`服务器即可。

## 全局安装npm包需要sudo的问题

20170116更新：

如果已经装了`nvm`还是报错的，直接终端执行：`sudo chown -R $USER:$GROUP ~/.nvm`

1.第一种解决方案：利用`nvm`安装`node`直接避免这种问题
```bash
# 安装NVM
> curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.1/install.sh | bash
# 用NVM安装最新版本Node（截至当前20151230最新版本为5.1.1）
> nvm install v5.1.1
> nvm use v5.1.1
```

2.第二种解决方案：

创建一个目录用户关于全局安装包
```bash
> mkdir "${HOME}/.npm-packages"
```

将下面代码贴到`.bashrc/.zshrc`:
```
`NPM_PACKAGES="${HOME}/.npm-packages"`
prefix=${HOME}/.npm-packages
NODE_PATH="$NPM_PACKAGES/lib/node_modules:$NODE_PATH"
PATH="$NPM_PACKAGES/bin:$PATH"
```

然后让`.bashrc/.zshrc`生效

```bash
> source ~/.bashrc
```

## hombrew libevent not link

在终端输入下面命令解决：
```bash
sudo chown -R $USER $(brew --prefix)
```

## 禁止生成.DS_store文件

在终端输入下面命令之后重启Mac：
```bash
defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool TRUE
```

若想恢复的话输入下面命令之后重启Mac：
```bash
defaults delete com.apple.desktopservices DSDontWriteNetworkStores
```
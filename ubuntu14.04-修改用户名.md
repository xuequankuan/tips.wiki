1、usermod -l newuser olduser
若提示usermod: user tom is currently used by process 6886则应退出olduser的登录，一般一个系统存在一个普通用户和一个root用户，此时可通过ssh服务以root用户身份登录ubuntu(sudo vim /etc/ssh/sshd_config 文件中将PermitRootLogin without passwd 改为PermitRootLogin yes)，id olduser查看用户userid，pkill -u olduser uid    pkill -9 -u olduser后再次执行usermod命令
2、groupmod -n newuser olduser
3、usermod -d /home/newuser -m newuser 

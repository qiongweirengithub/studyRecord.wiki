``top  

top -Hp pid                   ->  查询pid程序的详情

vim /proc/sys/vm/swappiness   ->   查询swap设置

swap -s                       ->   查看swap分区挂载位置

swapoff  /dev/sda3            ->   关闭swap, 会将swap内存迁移至内存,一定保证内存大小大于swap

swapon /dev/sda3              ->   开启swap


sudo swapoff -a
sudo swapon -a


cat /etc/sysctl.conf          ->   查询系统整体的配置


sudo -u tomcat jstack 6836    ->   6836为

远程登录windows服务器 : 
  
   rdesktop  -r clipboard:PRIMARYCLIPBOARD -r sound:local -r disk:h=/home/qunar-qw/Downloads  10.90.53.131


系统自启动命令:
  16.0.0  -> systemctl
  14.0.0  -> chkconfig
  1. 脚本目录 -> /etc/init.d/xxx.sh
  2. chmod +x xxx.sh 
  3. update-rc xxx.sh default 90
  3. update-rc xxx.sh remove
[教程1](https://www.linuxidc.com/Linux/2017-09/147166.htm)
[教程2](https://blog.csdn.net/maxuearn/article/details/79879912)
[教程3](https://blog.csdn.net/upshi/article/details/53884770)



开机执行脚本 : 
https://www.linuxidc.com/Linux/2017-09/147166.htm

开机启动服务 : 
https://blog.csdn.net/roet80736/article/details/79645239


程序后台运行指令:
  shell &


kill 程序
ps -ef|grep 'fusuma' |grep -v grep | cut -c 9-15 |xargs kill -9





基本原理：

1、配置2个服务器，分别安装nginx和keepalived
2、他们互为备份，不分主从；需要配置nginx 和 keepalived
3、配置keepalived 监控 nginx 可以通过端口 或者 进程；监控端口貌似最好


keepalived支持配置监控脚本，我们可以通过脚本监控NginX的状态，如果状态不正常则进行一系列的操作，最终仍不能恢复NginX则杀掉keepalived，使得从服务器能够接管服务。

如何监控NginX的状态
最简单的做法是监控NginX进程，更靠谱的做法是检查NginX端口，最靠谱的做法是检查多个url能否获取到页面。

如何尝试恢复服务
如果发现NginX不正常，重启之。等待3秒再次校验，仍然失败则不再尝试。杀掉keepalived进程
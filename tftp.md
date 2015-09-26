1.下载

    $ sudo apt-get install tftpd-hpa tftp-hpa xinetd

2.修改

    $ sudo gedit /etc/default/tftpd-hpa 

改为

    TFTP_USERNAME="tftp"
    TFTP_DIRECTORY="/srv/tftpboot"
    TFTP_ADDRESS="0.0.0.0:69"
    TFTP_OPTIONS="-l -c -s"

TFTP_DIRECTORY 为工作目录，这里设置为 /srv/tftpboot 。
配置相关服务文件。进入根目录下的etc文件夹（cd /etc/），首先看目录中有没有一个xinetd.conf文件，如果没有则新建一个，有的话查看内容，看是否与下面的一致，若不一致则修改，内容如下:

    $ sudo vim /etc/xinetd.conf

    # Simple configuration file for xinetd
    #
    # Some defaults, and include /etc/xinetd.d/
    defaults 
    {
        # Please note that you need a log_type line to be able to use log_on_success
        # and log_on_failure. The default is the following :
        # log_type = SYSLOG daemon info
    } 
    includedir /etc/xinetd.d 

然后进入xinetd.d文件夹（cd xinetd.d），查看是否有一个tftp文件，如果没有就新建一个，如果有的话就查看内容是否与下面的一致，不一致则修改，内容如下：

    $ sudo vim /etc/xinetd.d/tftp
    service tftp 
    { 
        socket_type = dgram 
        wait = yes 
        disable = no 
        user = root 
        protocol = udp 
        server = /usr/sbin/in.tftpd 
        server_args = -s /srv/tftpboot 
        log_on_success += PID HOST DURATION 
        log_on_failure += HOST 
    } 

其中server_args一行是配置服务器的文件存放的位置，就是进行tftp传输的时候，都是从该文件夹中搜索文件的

、重新启动服务。这也是我经常疏忽的一步，当配置好tftp的配置文件后，需要重新启动一下xinetd，在终端中输入 sudo /etc/init.d/xinetd reload，重新加载一下进程，再输入 sudo /etc/init.d/xinetd restart，重启服务。记住，每次修改完配置文件后，都需要重新启动一下服务。

4. tftp 客户端简单测试

    $ tftp &lt;SERVER_IP&gt;

    tftp>get XXX

    tftp>put XXX

5. uboot 中通过 tftp 客户端下载文件

    uboot> tftp &lt;mem_addr&gt; &lt;fileName&gt;

注意，在工作目录中最好使用文件，软连接貌似找不到文件......

    uboot> tftp 0x30800000 fl2440.yaffs2
    uboot> nand erase 0x00600000 0x0fa00000
    uboot> nand write.yaffs2 0x30800000 0x00600000 0x1900000
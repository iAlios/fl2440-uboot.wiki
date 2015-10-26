对于大家拿着板子开发，为了对 nand 进行直接烧入bin文件。通过 openocd 可以直接通过 jlink 或 openjtag 等方式链接到开发板上，接着使用 openocd 打开 telnet 工具之后直接向目标板上进行烧写执行文件。
### openocd 架构
对于 openocd 来说主要的内容是 jtag 协议上的实现，下面是其相应的架构：

    +----------------+----------------+----------------+
    |    jtagcore    |    jtagtcl     |    jtagcmd     |
    +----------------+----------------+----------------+
    |                    jtagiface                     |
    +--------------------------------------------------+
    |                    jtagdriver                    |
    +--------------------------------------------------+

### openocd 配置
在 openocd 执行过程中，会默认加载在当前目录中存放的 openocd.cfg 作为默认配置，因此仅仅只需修改 openocd.cfg 既可。这里使用的是 openjtag 为例进行配置，因此将 openocd/target/interface/openjtag.cfg 为模板，然后添加目标板相关的配置，操作如下：

    xxxxx@vbox-ubu:~/openocd$ cp target/interface/openjtag.cfg openocd.cfg

这里以 FL2440 为例进行配置，FL2440 是 s3c2440 为主芯片的开发板，因此将 s3c2440 的配置导入到 openocd.cfg 文件中：

    xxxxx@vbox-ubu:~/openocd$ cat target/target/samsung_s3c2440.cfg >> openocd.cfg

接下来配置 telnet, gdb 相关的端口，如下操作：

    xxxxx@vbox-ubu:~/openocd$ vim openocd.cfg

追加如下内容：

    #telnet port
    telnet_port 4444
    #gdb prot
    gdb_port 3333

这时候也需要对时钟进行配置：

    #jtag speed
    jtag_rclk 500

然后修改目标版本的内容 TARGETNAME ,进行如下修改：

    if { [info exists TARGETNAME] } {
       set _TARGETNAME $TARGETNAME
    } else {
       set _TARGETNAME fl2440
    }
    set _TARGETNAME $_CHIPNAME.cpu
    target create $_TARGETNAME arm920t -endian $_ENDIAN -chain-position $_TARGETNAME -variant arm920t
    
    $_TARGETNAME configure -work-area-phys 0x200000 -work-area-size 0x4000 -work-area-backup 1

添加 nand 操作配置

    #nand configure
    if { [info exists NANDNAME] } {
       set _NANDNAME $NANDNAME
    } else {
       set _NANDNAME $_CHIPNAME.nand
    }
    
    #nand configuration
    nand device $_NANDNAME $_CHIPNAME $_TARGETNAME

### openocd 运行
openocd 运行之后会显示如下内容：

    xxxxx@vbox-ubu:~/fl2440/fl2440-uboot$ openocd
    Open On-Chip Debugger 0.6.0-dev-00441-g30a4271 (2012-01-05-06:39)
    Licensed under GNU GPL v2
    For bug reports, read
            http://openocd.sourceforge.net/doc/doxygen/bugs.html
    Info : only one transport option; autoselect 'jtag'
    RCLK - adaptive
    trst_and_srst separate srst_gates_jtag trst_push_pull srst_open_drain
    Info : RCLK (adaptive clock speed) not supported - fallback to 500 kHz
    Info : JTAG tap: s3c2440.cpu tap/device found: 0x0032409d (mfg: 0x04e, part: 0x0324, ver: 0x0)
    Info : Embedded ICE version 2
    Info : s3c2440.cpu: hardware has 2 breakpoint/watchpoint units
    Info : accepting 'telnet' connection from 4444

这样通过 telnet 127.0.0.1 4444 链接到 openocd 上进行控制操作。
### openocd 常见指令

### telnet 使用
##### (1) nand 操作指令

    xxxxxx@vbox-ubu:~$ telnet 127.0.0.1 4444
    Trying 127.0.0.1...
    Connected to 127.0.0.1.
    Escape character is '^]'.
    Open On-Chip Debugger
    > nand
    nand   nand check_bad_blocks bank_id [offset length]
      nand device bank_id driver target [driver_options ...]
      nand drivers   nand dump bank_id filename offset length ['oob_raw'|'oob_only']
      nand erase bank_id [offset length]
      nand info [banknum | first_bank_num last_bank_num]
      nand init   nand list
      nand probe bank_id
      nand raw_access bank_id ['enable'|'disable']
      nand verify bank_id filename offset
                ['oob_raw'|'oob_only'|'oob_softecc'|'oob_softecc_kw']
      nand write bank_id filename offset
                ['oob_raw'|'oob_only'|'oob_softecc'|'oob_softecc_kw']
    nand : command requires more arguments
    in procedure 'nand'

##### (2) cpu 操作指令

##### (3) gdb 操作指令
先建立一个.gdbinit脚本，注意端口需要同上述配置 gdb_port 的内容一致，内容如下：

        target remote localhost:3333
        monitor reset
        monitor halt
        load
        break main

然后通过对 arm-linux-gdb 进行指定调试文件即可

        $ arm-linux-gdb <elf文件>

这样就能进入到 gdb 调试模式了：

    xxxx@vbox-ubu:~/fl2440/fl2440-uboot$ arm-linux-gdb build/u-boot
    GNU gdb 6.7
    Copyright (C) 2007 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
    and "show warranty" for details.
    This GDB was configured as "--host=i686-pc-linux-gnu --target=arm-linux"...
    warning: Unable to find dynamic linker breakpoint function.
    GDB will be unable to debug shared library initializers
    and track explicitly loaded dynamic code.
    0x1d3e0fb4 in ?? ()
    JTAG tap: s3c2440.cpu tap/device found: 0x0032409d (mfg: 0x04e, part: 0x0324, ver: 0x0)
    NOTE! DCC downloads have not been enabled, defaulting to slow memory writes. Type 'help dcc'.
    NOTE! Severe performance degradation without fast memory access enabled. Type 'help fast'.
    Halt timed out, wake up GDB.
    timed out while waiting for target halted
    in procedure 'halt'
    Loading section .text, size 0x65ec4 lma 0x30008000

这样就可以进行调试咯!!!!
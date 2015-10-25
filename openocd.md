### openocd 架构

### openocd 配置
openocd 进行配置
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
    &gt; nand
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
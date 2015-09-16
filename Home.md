Welcome to the fl2440-uboot-2010.09 wiki!

  常见工具

    * [jffs](https://github.com/iAlios/fl2440-uboot-2010.09/wiki/jffs)
    * [tftp](https://github.com/iAlios/fl2440-uboot-2010.09/wiki/tftp)

安装 kernel 和 文件系统

(一) tftp 安装
    a) 使用 tftp 下载
    
    // 下载文件，格式： tftp &lt;mem_addr&gt; &lt;file&gt;
    fl2440 > tftp 0x30100000 uImage
    // 清理 nand 空间(必须), 其格式： nand erase &lt;nand_addr&gt; &lt;size&gt;
    fl2440 > nand erase 0x00100000 0x20000
    // 将内存内容写入 nand flash ，其格式： nand write &lt;mem_addr&gt; &lt;nand_addr&gt; &lt;size&gt;
    fl2440 > nand write 0x30100000 0x00100000 0x20000
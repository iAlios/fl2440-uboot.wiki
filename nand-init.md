uboot nand 相关的初始化分析
===
## 启动 nand
在 arch/arm/lib/board.c 文件中的 start_armboot 函数里面负责初始化所有设备，及启动 main_loop 的主要入口。

    #if defined(CONFIG_CMD_NAND)
        puts ("NAND:  ");
        nand_init();		/* go init the NAND */
    #endif

在 nand_init 函数(在 drivers/mtd/nand/nand.c 文件中定义)中 通过 nand_init_chip 函数初始化 nand 相关的内容，比如 nand_info 等。

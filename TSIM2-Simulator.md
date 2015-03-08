# TSIM2模拟器
## 简介
TSIM是一个SPARC处理器架构的通用模拟器，可以模拟基于ERC32和LEON系列处理器的计算机系统。
TSIM具有如下特性：
<br>——模拟ERC32、LEON2/3/4架构的处理器
<br>——卓越的性能：高端PC机上指令执行速度可达到60MIPS
<br>——处理器待机模式，允许超实时仿真
<br>——单独运行模式和远程gdb连接模式
<br>——可以提供库来拓展模拟器架构
<br>——采用64bit表示时间，模拟时间无限制
<br>——指令追踪缓冲区
<br>——EDAC模拟（ERC32）
<br>——MMU模拟（LEON2/3/4）
<br>——SRAM模拟和SDRAM的功能性模拟
<br>——本地高速暂存存储器（LEON3/4）
<br>——可加载用户自定义的设备模块
<br>——非抢占式执行时间表
<br>——代码执行范围监测
<br>——指令跟踪缓存
<br>——带有标识信息的栈回溯
<br>——设置检查点以保存和恢复完整的模拟器状态
<br>——断点和监测点的数量没有上限
<br>——针对GR712、UT699、UT700和AT697的预定义功能模拟模块
<br>TSIM支持的操作系统有：Solaris 2.8, Linux, Linux-x64, Windows XP/7, 和 带Cygwin UNIX模拟器的Windows XP/7。
##  基本操作
###  概况
TSIM可以工作于两种模式：standalone和attached to gdb。Standalone模式中：ERC32和LEON的应用程序可以通过命令行直接加载模拟运行。TSIM提供了许多命令可用于检测数据、设置断点和advance simulation。连接gdb模式下：gdb就类似于TSIM的远程终端，应用程序的加载和调试都通过gdb来完成。
#### 启动模拟器
<br>TSIM的启动命令如下：
<br>tsim-erc32 [options] [input_files]
<br>tsim-leon [options] [input_files]
<br>tsim-leon3 [options] [input_files]
<br>tsim-leon4 [options] [input_files]
<br>其中option字段的选项有：
<br>-ahbm ahb_module
<br>使用 ahb_模块作为可加载的 AHB 模块而不是ahb.so (LEON only)。如果存在多个AHB模块要加载的话，-ahbm做多支持加载16个模块。可以在系统中的环境变量TSIM_MODULE_PATH里加入模块的搜索路径。
<br>-asi1noallocate
<br>使得ASI一次读写不分配缓存空间（LEON3/4）。
<br>-at697e
<br>根据the Atmel AT697E 设备（LEON2）来配置缓存。
<br>-banks ram_banks
<br>设置SRAM存储器划分ram bank的数量，支持1、2和4。默认值是1（LEON）。
<br>-bopt
<br>使得 idle-loop 最优化。
<br>-bp
<br>开启 LEON3/4 处理器的分支预测。
<br>-c file
<br>在启动模拟器是读取命令行文件并执行其中的命令。
<br>-cfg file
<br>从文件中读取额外的配置选项。
<br>-cfgreg_and and_mask, -cfgreg_or or_mask
<br>修复Leon配置寄存器（0x80000024），新的值是：（reg & and_mask）| or_mask（LEON2）
<br>-cpm cp_module
<br>将cp_module作为一个可装载的协处理器模块的文件名（LEON）。环境变量TSIM_MODULE_PATH可以被设置为以“:”（WIN32下是“;”）为间隔的搜索路径。
-cas
当运行一个VXWORKS SMP镜像时，SPARCV9的“casa”指令可以被使用。-cas选项是这条指令有效。（LEON3/4）
<br>-dcsize size
<br>设置LEON数据缓存的固定大小。允许设置2的幂次方大小（KB），对于LEON2，可设置范围是1-64（KB）；对于LEON3/4，可设置的范围是1-256（KB）。默认值是4KB。
<br>-dlock
<br>开启数据缓冲存储器的行同步，默认不开启。
<br>-dlram addr size
<br>允许在地址addr处分配sizeKB大小的局部数据缓存（LEON3/4）。
<br>-dlsize size
<br>设置LEON处理器的数据缓存的行大小（单位是字节）。允许设定的值是16或者32，默认的是16。
<br>-drepl repl
<br>设置LEON处理器数据缓存的替换算法。允许的值是rnd（随机替换算法——LEON2默认算法）、lru（最近最少访问算法——LEON2/3的默认算法）和lrr（）
<br>-dsets sets
<br>-exc2b
<br>-ext nr
<br>-fast_uart
<br>-fpm fp_module
<br>-freq system_clock
<br>-gdb
<br>-gr702rc
<br>-grfpu
<br>-hwbp
<br>-icsize size
<br>-ift
<br>-ilock
<br>-ilram addr size
<br>-ilsize size
<br>-iom io_module
<br>-irepl repl
<br>-isets sets
<br>-iwde
<br>-l2wsize size
<br>-logfile filename
<br>-mfailok
<br>-mflat
<br>-mmu
<br>-nb
<br>-nfp
<br>-nomac
<br>-noreadline
<br>-nosram
<br>-nothreads
<br>-notimers
<br>-nouart
<br>-nov8
<br>-nrtimers val
<br>-numbp num
<br>-numwp num
<br>-nwin win
<br>-port portnum
<br>-pr
<br>-ram ram_size
<br>-rest file_name
<br>-rom rom_size
<br>-rom8, -rom16
<br>-rtems ver
<br>-sametimerirq
<br>-sdram sdram_size
<br>-sdbanks <1|2>
<br>-sym file
<br>-timer32
<br>-timerirqbase number
<br>-tsc691
<br>-tsc695e
<br>-uartX device
<br>-ut699
<br>-wdfreq freq
<br>命令行的选项字段也可以在主目录在的 .tsimcfg 文件中指定，命令行程序运行时会自动读取。
在Win7中启动结果如下：
 
## Standalone模式下的命令
<br>TSIM动态加载libreadline.so模块，该模块提供历史命令查询和tab键自动补全的功能。如果缺少libreadline.so模块，TSIM命令行就缺少以上功能。
<br>如果在主目录下存在 .tsimrc的文件，它将作为一个批处理文件，在模拟器启动时自动加载运行。
### Standalone模式下的命令
<br>batch file
<br>执行关于TSIM命令的批处理文件。
<br>+bp, break address
<br>在摸个地址处设置断点。
<br>bp, break
<br>打印所有断点。
<br>-bp, del [num]
<br>删除某个断点，num省略则删除所有断点。
<br>bt
<br>cont [count/time]
<br>coverage <enable | disable | save [file_name] | clear | print address [len]>
<br>dis [addr] [count]
<br>echo string
<br>edac [clear | cerr | merr address]
<br>event
<br>flush [all | icache | dcache | addr]
<br>float
<br>gdb
<br>go [address] [count/time]
<br>help
<br>hist [length]
<br>icache, dcache
<br>inc time
<br>inst [length]
<br>leon
<br>load files
<br>l2cache
<br>mec
<br>mem [addr] [count]
<br>vmem [vaddr] [count]
<br>mmu
<br>quit
<br>perf [reset]
<br>prof [0|1] [stime]
<br>reg [reg_name value]
<br>reset
<br>restore file
<br>run [addr] [count/time]
<br>save file
<br>step
<br>sym [file]
<br>trace [num]
<br>version
<br>walk address [iswrite|isid|issu]*
<br>watch address
<br>wmem, wmemh, wmemb address value
<br>xwmem asi address value
## 动态调试信息
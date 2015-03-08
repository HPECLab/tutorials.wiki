# 简介
TSIM是一个SPARC处理器架构的通用模拟器，可以模拟基于ERC32和LEON系列处理器的计算机系统。
TSIM具有如下特性：
<p>• Emulation of ERC32 and LEON2/3/4 processors
<p>• Superior performance: up to 60 MIPS on high-end PC (Intel i7-2600K @3.4GHz)
<p>• Accelerated processor standby mode, allowing faster-than-realtime simulation speeds
  • Standalone operation or remote connection to GNU debugger (gdb)
  • Also provided as library to be included in larger simulator frameworks
• 64-bit time for practically unlimited simulation periods
• Instruction trace buffer
• EDAC emulation (ERC32)
• MMU emulation (LEON2/3/4)
• SRAM emulation and functional emulation of SDRAM (with SRAM timing) (LEON2/3/4)
• Local scratch-pad RAM (LEON3/4)
• Loadable modules to include user-defined I/O devices
• Non-intrusive execution time profiling
• Code coverage monitoring
• Instruction trace buffer
• Stack backtrace with symbolic information
• Check-pointing capability to save and restore complete simulator state
• Unlimited number of breakpoints and watchpoints
• Pre-defined functional simulation modules for GR712, UT699, UT700 and AT697
TSIM支持的操作系统有：Solaris 2.8, Linux, Linux-x64, Windows XP/7, 和 带Cygwin UNIX模拟器的Windows XP/7。
# 基本操作
## 概况
TSIM可以工作于两种模式：standalone和attached to gdb。Standalone模式中：ERC32和LEON的应用程序可以通过命令行直接加载模拟运行。TSIM提供了许多命令可用于检测数据、设置断点和advance simulation。连接gdb模式下：gdb就类似于TSIM的远程终端，应用程序的加载和调试都通过gdb来完成。
## 启动模拟器
TSIM的启动命令如下：
tsim-erc32 [options] [input_files]
tsim-leon [options] [input_files]
tsim-leon3 [options] [input_files]
tsim-leon4 [options] [input_files]
其中option字段的选项有：
-ahbm ahb_module
使用 ahb_模块作为可加载的 AHB 模块而不是ahb.so (LEON only)。如果存在多个AHB模块要加载的话，-ahbm做多支持加载16个模块。可以在系统中的环境变量TSIM_MODULE_PATH里加入模块的搜索路径。
-asi1noallocate
Makes ASI 1 reads not allocate cache lines (LEON3/4 only).
-at697e
根据the Atmel AT697E 设备 (LEON2 only)来配置缓存。
-banks ram_banks
设置SRAM存储器划分ram bank的数量，支持1、2和4。默认值是1 (LEON only).
-bopt
使得 idle-loop 最优化。
-bp
开启 LEON3/4 处理器的分支预测。
-c file
在启动模拟器是读取命令行文件并执行其中的命令。
-cfg file
从文件中读取额外的配置选项。
-cfgreg_and and_mask, -cfgreg_or or_mask
-cpm cp_module
-cas
-dcsize size
-dlock
-dlram addr size
-dlsize size
-drepl repl
-dsets sets
-exc2b
-ext nr
-fast_uart
-fpm fp_module
-freq system_clock
-gdb
-gr702rc
-grfpu
-hwbp
-icsize size
-ift
-ilock
-ilram addr size
-ilsize size
-iom io_module
-irepl repl
-isets sets
-iwde
-l2wsize size
-logfile filename
-mfailok
-mflat
-mmu
-nb
-nfp
-nomac
-noreadline
-nosram
-nothreads
-notimers
-nouart
-nov8
-nrtimers val
-numbp num
-numwp num
-nwin win
-port portnum
-pr
-ram ram_size
-rest file_name
-rom rom_size
-rom8, -rom16
-rtems ver
-sametimerirq
-sdram sdram_size
-sdbanks <1|2>
-sym file
-timer32
-timerirqbase number
-tsc691
-tsc695e
-uartX device
-ut699
-wdfreq freq
命令行的选项字段也可以在主目录在的 .tsimcfg 文件中指定，命令行程序运行时会自动读取。
在Win7中启动结果如下：
 
# Standalone模式下的命令
TSIM动态加载libreadline.so模块，该模块提供历史命令查询和tab键自动补全的功能。如果缺少libreadline.so模块，TSIM命令行就缺少以上功能。
如果在主目录下存在 .tsimrc的文件，它将作为一个批处理文件，在模拟器启动时自动加载运行。
Standalone模式下的命令
batch file
执行关于TSIM命令的批处理文件。
+bp, break address
在摸个地址处设置断点。
bp, break
打印所有断点。
-bp, del [num]
删除某个断点，num省略则删除所有断点。
bt
cont [count/time]
coverage <enable | disable | save [file_name] | clear | print address [len]>
dis [addr] [count]
echo string
edac [clear | cerr | merr address]
event
flush [all | icache | dcache | addr]
float
gdb
go [address] [count/time]
help
hist [length]
icache, dcache
inc time
inst [length]
leon
load files
l2cache
mec
mem [addr] [count]
vmem [vaddr] [count]
mmu
quit
perf [reset]
prof [0|1] [stime]
reg [reg_name value]
reset
restore file
run [addr] [count/time]
save file
step
sym [file]
trace [num]
version
walk address [iswrite|isid|issu]*
watch address
wmem, wmemh, wmemb address value
xwmem asi address value
# 动态调试信息

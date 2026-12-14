# 内核引导过程：第一部分

如果你读过我之前关于 Linux x86_64 [汇编语言](https://en.wikipedia.org/wiki/Assembly_language)的[文章](https://github.com/0xAX/asm)，你可能会发现我已经开始对底层编程产生兴趣。我写过一系列关于 [x86_64](https://en.wikipedia.org/wiki/X86-64) Linux 汇编编程的文章，同时也开始研究 Linux 内核源代码。我一直对底层发生的事情着迷：程序如何在 CPU 上执行，它们在内存中如何布局，内核如何调度进程和管理资源，网络协议栈在底层如何运作，以及许多其他细节。这个系列就是我分享这段探索历程的方式。

> [!NOTE]
> 这不是 Linux 内核的官方文档，而是一个学习项目。我不是专业的 Linux 内核开发者，日常工作中也不编写内核代码。学习 Linux 内核的工作原理只是我的爱好。如果你发现有不清楚的地方、发现错误，或者有任何问题或建议，欢迎随时联系我：你可以在 X 上找我 [0xAX](https://twitter.com/0xAX)，给我发[邮件](mailto:anotherworldofworld@gmail.com)，或者提交一个新的 [issue](https://github.com/0xAX/linux-insides/issues/new)。我始终欢迎并感谢你的反馈。

这个系列的主要目标是为想要开始学习 Linux 内核工作原理的读者提供一份指南。我们不仅会探究内核做了什么，还会尝试理解它是如何做的以及为什么这样做。尽管这些内容力求让每一个对 Linux 内核感兴趣的人都能看懂，但仍然强烈建议你在开始阅读这些笔记之前具备一些基础知识。如果你想动手试验内核代码，首先最好安装一个 [Linux 发行版](https://en.wikipedia.org/wiki/Linux_distribution)。此外，在这些页面中我们会看到大量 [C](https://en.wikipedia.org/wiki/C_(programming_language)) 和[汇编](https://en.wikipedia.org/wiki/Assembly_language)代码，因此非常需要你对这两种编程语言有良好的理解。

> [!IMPORTANT]
> 我开始写这个系列时，内核的最新版本是 `3.18`。从那以后发生了很多变化，我正在尽可能地更新内容以反映现代内核，目前的重点是 v7.3+。随着内核的演进，我会继续修订这些文章。

介绍就到这里，让我们开始深入 Linux 内核吧！

## 神奇的电源按钮，接下来会发生什么？

尽管这是一系列关于 Linux 内核的文章，我们并不会直接从内核代码开始。首先，让我们退一步，看看在内核登场之前发生了什么。一切都从你打开电脑的那一刻开始，我们也将从这里讲起。

当你按下笔记本或台式电脑上那个“神奇”的电源按钮时，[主板](https://en.wikipedia.org/wiki/Motherboard)会向[电源](https://en.wikipedia.org/wiki/Power_supply)发送信号。作为响应，电源会向电脑的其他组件提供合适的电量。一旦主板收到[电源备妥信号](https://en.wikipedia.org/wiki/Power_good_signal)，它就会触发 CPU 启动。随后 CPU 执行复位：清除寄存器中残留的数据，并为每个寄存器加载预定义的值，为引导过程的第一条指令做好准备。

每个 **x86_64** 处理器都从一种叫做[实模式](https://en.wikipedia.org/wiki/Real_mode)的特殊模式开始执行。这种模式的存在是出于历史原因，即为了与最早的处理器保持兼容。从最初的 [8086](https://en.wikipedia.org/wiki/Intel_8086) 到如今的现代 64 位 CPU，所有 x86 兼容处理器都支持实模式。

**8086** 是一款 16 位微处理器。这基本上意味着它的通用寄存器和指令指针都是 `16` 位宽。然而，这款芯片却设计了 `20-bit` 的物理内存地址总线，也就是用于选择内存位置的一组电气线路。借助 `20` 根地址线，CPU 可以形成从 `0x00000` 到 `0xFFFFF` 的地址，恰好能够访问 `1 MB`(即 `2^20` 字节)的物理内存。

由于 **8086** 处理器的寄存器只有 `16` 位宽，它们能存放的最大值是 `0xFFFF`，即 `65_535`。这意味着，仅使用单个 16 位的值，CPU 一次最多只能直接寻址 64 KB 的内存。这就引出了一个问题：一个只有 16 位寄存器的处理器如何访问 20 位的地址？答案是[内存分段](https://en.wikipedia.org/wiki/Memory_segmentation)。

为了利用 20 位地址总线提供的整个 1 MB 空间，**8086** 使用了段。每个段最长 `65_536` 字节，并且可以从任意 16 字节边界开始，因此段与段之间可能会重叠。CPU 不是只用一个值来标识内存位置，而是使用两个值：

1. 段选择子：标识一个 64 KB 段的起始位置(基地址)，由 `cs`(代码段)寄存器的值表示。
2. 偏移量：指定目标地址在该段内的偏移距离，由 `ip` 寄存器的值表示。

对于要执行的指令来说，使用的就是 `cs` 和 `ip` 寄存器。数据则以同样的方式通过 `ds`、`es` 和 `ss` 段寄存器来访问。

在实模式下，给定段选择子对应的基地址按如下方式计算：

```
Base Address = Segment Selector << 4
```

为了计算最终的物理内存地址，CPU 会将基地址与偏移量相加：

```
Physical Address = Base Address + Offset
```

例如，如果 `cs:ip` 的值是 `0x2000:0x0010`，那么对应的物理地址将是：

```python
>>> hex((0x2000 << 4) + 0x0010)
'0x20010'
```

如果我们取段选择子和偏移量的最大可能值 `0xFFFF:0xFFFF`，得到的地址将是：

```python
>>> hex((0xffff << 4) + 0xffff)
'0x10ffef'
```

这样我们就得到了地址 `0x10FFEF`，它超出 1 MB 边界 `65_519` 字节。由于在最初的 **8086** CPU 的实模式下，CPU 只能访问前 1 MB 内存，任何高于 `0xFFFFF` 的地址都会回绕到地址空间的起始处。在现代的 **386+** CPU 上，即使在实模式下物理总线也更宽，但地址计算仍然基于 `segment:offset`。

现在我们已经了解了实模式的基础知识及其内存寻址的局限，让我们回到硬件复位之后的状态。

## 复位后执行的第一段代码

系统刚刚上电，复位信号已经释放，处理器正在苏醒并准备执行第一条指令。[80386](https://en.wikipedia.org/wiki/Intel_80386) 及之后的 CPU 在硬件复位后会设置如下[寄存器](https://en.wikipedia.org/wiki/X86#x86_registers)值：

| 寄存器             | 值           | 含义                                                                           |
| ------------------ | ------------ | ------------------------------------------------------------------------------ |
| `ip`               | `0xFFF0`     | 指令指针；执行从当前代码段内的此处开始                                         |
| `cs` (selector)    | `0xF000`     | 复位后可见的代码段选择子值                                                     |
| `cs` (base)        | `0xFFFF0000` | 复位期间加载到 `cs` 中的隐藏描述符基地址                                       |

在实模式下，基地址通常是将 16 位段选择子的值左移 4 位，从而得到一个 20 位的物理地址。然而，在硬件复位之后，第一条指令会位于一个特殊的地址。我们可以看到，`cs` 寄存器中的段选择子被加载为 `0xF000`，而隐藏的基地址被加载为 `0xFFFF0000`。处理器不会使用通常的公式来计算地址，而是将这个值用作第一条指令的基地址。有了基地址和偏移量(来自 `ip` 寄存器)的值，起始地址将是：

```python
>>> hex(0xffff0000 + 0xfff0)
'0xfffffff0'
```

我们得到了 `0xFFFFFFF0`，它位于 4GB 以下 16 字节处。这是 CPU 复位后开始执行的第一个地址。这个地址有一个特殊的名字：[复位向量](https://en.wikipedia.org/wiki/Reset_vector)。它是 CPU 期望在复位后找到第一条待执行指令的内存位置。通常它包含一条[跳转](https://en.wikipedia.org/wiki/JMP_%28x86_instruction%29)(`jmp`)指令，指向 [BIOS](https://en.wikipedia.org/wiki/BIOS) 或 [UEFI](https://en.wikipedia.org/wiki/UEFI) 的入口点。例如，如果我们查看 [coreboot](https://www.coreboot.org/) 的[源代码](https://github.com/coreboot/coreboot/blob/main/src/cpu/x86/entry16.S)，就会在那里看到它：

<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/main/src/cpu/x86/entry16.S#L155-L159 -->
```assembly
  /* This is the first instruction the CPU runs when coming out of reset. */
.section ".reset", "ax", %progbits
.globl _start
_start:
	jmp		_start16bit
```

为了证明这段代码位于 `0xFFFFFFF0` 地址处，我们可以查看[链接器脚本](https://github.com/coreboot/coreboot/blob/main/src/arch/x86/bootblock.ld)：

<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/main/src/arch/x86/bootblock.ld#L8-L8 -->
```linker-script
#define RESET_VECTOR 0xfffffff0
```

<!-- https://raw.githubusercontent.com/coreboot/coreboot/refs/heads/main/src/arch/x86/bootblock.ld#L78-L81 -->
```linker-script
	. = RESET_VECTOR;
	.reset . : {
		*(.reset);
	}
```

地址 `0xFFFFFFF0` 远大于 `0xFFFFF`(1MB)。CPU 如何在实模式下访问这个地址？答案就是我们在上面看到的 `cs` 寄存器的隐藏基地址。通常的 `selector << 4` 公式无法得出高于 `0x10FFEF` 的地址，但在复位后，基地址是 `0xFFFF0000`，因此即使在实模式下，CPU 也能到达 4GB 地址空间的顶端。这种情况只会持续到第一次远跳转重新加载 `cs` 为止。此后，基地址又会按照通常的方式计算。

当 CPU 苏醒时，它会读取 `0xFFFFFFF0` 地址处的跳转指令，跳转到固件中，漫长的引导过程链条由此开始。这是引导 Linux 内核之路上的第一步。

## 从通电到引导程序

前面我们讲到，CPU 会从复位向量跳转到固件。在传统 PC 上，这个固件就是 BIOS；而在现代计算机上，则是 UEFI。接下来的几个部分将介绍传统 PC 使用 BIOS 的引导过程，UEFI 的引导过程或许会在之后介绍。

BIOS 的首要任务是让系统进入可工作的状态。它会执行一系列硬件检查和初始化工作，包括内存测试、外围设备设置、芯片组配置等，这些都属于 [POST](https://en.wikipedia.org/wiki/Power-on_self-test)(加电自检)流程的一部分。所有检查完成后，下一步就是寻找可以引导的操作系统。BIOS 并不会随便挑一块磁盘，而是按照引导顺序进行查找，这个顺序列表就存储在 BIOS 的配置中。

当 BIOS 尝试从硬盘引导时，它会寻找[引导扇区](https://en.wikipedia.org/wiki/Boot_sector)。对于使用 [MBR 分区布局](https://en.wikipedia.org/wiki/Master_boot_record)的硬盘，引导扇区就是第一个 `512` 字节的扇区。其中前 `446` 字节用于存放引导代码，随后是 `64` 字节的分区表，最后两个字节必须是 `0x55` 和 `0xAA`。这两个字节相当于告诉 BIOS：“没错，这个设备是可引导的”。一旦 BIOS 找到有效的引导扇区，就会把它复制到固定的内存地址 `0x7C00` 处，然后跳转到该地址开始执行。

一般来说，实模式下的内存映射如下：

| 地址范围              | 描述                                 |
|-----------------------|--------------------------------------|
| 0x00000000-0x000003FF | 实模式中断向量表                     |
| 0x00000400-0x000004FF | BIOS 数据区                          |
| 0x00000500-0x00007BFF | 未使用                               |
| 0x00007C00-0x00007DFF | 引导程序                             |
| 0x00007E00-0x0009FBFF | 未使用                               |
| 0x0009FC00-0x0009FFFF | 扩展 BIOS 数据区                     |
| 0x000A0000-0x000BFFFF | 显存(VRAM)                           |
| 0x000B0000-0x000B7FFF | 单色显示内存                         |
| 0x000B8000-0x000BFFFF | 彩色显示内存                         |
| 0x000C0000-0x000C7FFF | 显卡 ROM BIOS                        |
| 0x000C8000-0x000EFFFF | BIOS 影子区                          |
| 0x000F0000-0x000FFFFF | 系统 BIOS                            |

我们可以做个简单的实验，编写一段非常原始的引导代码：

```assembly
;;
;; Note: this example is written using NASM assembler
;;
[BITS 16]

boot:
    ;; Symbol to print
    mov al, '!'
    ;; TTY-style text output
    mov ah, 0x0e
    ;; Display page number
    mov bh, 0x00
    ;; Color
    mov bl, 0x07
    ;; Interrupt call
    int 0x10
    jmp $

times 510-($-$$) db 0

db 0x55
db 0xaa
```

你可以使用以下命令构建并运行这段代码：

```bash
nasm -f bin boot.S && qemu-system-x86_64 boot -nographic
```

这条命令会让 [QEMU](https://www.qemu.org/) 虚拟机把我们刚刚构建出的 `boot` 二进制文件当作磁盘镜像来使用。由于上述汇编代码生成的二进制文件满足引导扇区的要求(我们在末尾写入了魔术字节序列)，QEMU 会把这个二进制文件视为磁盘镜像的主引导记录(MBR)。

如果一切操作正确，运行上述命令后你会看到类似下面的输出：

```
SeaBIOS (version 1.17.0-5.fc42)

iPXE (https://ipxe.org) 00:03.0 CA00 PCI2.10 PnP PMM+06FCAEC0+06F0AEC0 CA00

Booting from Hard Disk...
!
```

当然，真实的引导扇区为了加载操作系统，代码要比这“稍微”多一些，而不只是打印一个感叹号，不过拿它来做实验还是挺有意思的。在这个例子中，代码运行在 `16` 位实模式下：BIOS 把控制权交给引导扇区时，处理器本来就处于实模式，而 `[BITS 16]` 伪指令只是让 NASM 按 16 位模式生成指令编码。程序启动后会调用 [0x10](https://en.wikipedia.org/wiki/INT_10H) 中断，它只是打印出 `!` 符号。`times` 伪指令用零把二进制文件填充到第 `510` 个字节。最后，我们“硬编码”写入最后两个魔术字节 `0x55` 和 `0xAA`。要退出虚拟机，可以按下 `Ctrl+a x`。

从这里开始，BIOS 就把控制权交给了引导程序。

## 引导程序阶段

能够引导 Linux 内核的引导程序有很多，比如 [GRUB 2](https://www.gnu.org/software/grub/)、[syslinux](http://www.syslinux.org/wiki/index.php/The_Syslinux_Project)、[systemd-boot](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html) 等。Linux 内核定义了一套[引导协议](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst)(Boot protocol)，规定了引导程序要支持 Linux 所必须满足的要求。在这一部分中，我们将简单看一下 GRUB 2 是如何完成加载的。

接着前面的内容继续：BIOS 现在已经选好了启动设备，找到了其中的引导扇区，将其加载到内存，并把控制权交给了位于那里的代码。GRUB 2 引导程序由多个[阶段](https://www.gnu.org/software/grub/manual/grub/grub.html#Images)组成。第一阶段的引导代码位于源文件 [boot.S](https://github.com/rhboot/grub2/blob/master/grub-core/boot/i386/pc/boot.S) 中。由于第一个引导扇区的空间有限，这段代码只有一个目标：把 [core image](https://www.gnu.org/software/grub/manual/grub/html_node/Images.html) 加载到内存并跳转过去执行。

core image 从 [diskboot.S](https://github.com/rhboot/grub2/blob/master/grub-core/boot/i386/pc/diskboot.S) 开始，它通常紧跟在磁盘的第一个扇区之后存放。`diskboot.S` 文件中的代码负责把 core image 的其余部分加载到内存中。core image 包含加载器本身的代码以及读取各种文件系统的驱动。整个 core image 加载到内存之后，程序会从 [grub_main](https://github.com/rhboot/grub2/blob/master/grub-core/kern/main.c) 函数继续执行。GRUB 在这里搭建它运行所需的环境：

- 初始化控制台，以便显示消息和菜单。
- 设置 root 设备，即 GRUB 读取模块和配置文件所用的磁盘。
- 加载并解析 GRUB 配置文件。
- 加载所需的模块。

这些工作完成后，我们就能看到熟悉的 GRUB 菜单，从中选择想要加载的操作系统。当我们选中某个菜单项时，GRUB 会执行 [boot](https://www.gnu.org/software/grub/manual/grub/grub.html#boot) 命令来引导所选的操作系统。那么加载器究竟是如何加载 Linux 内核的呢？要回答这个问题，我们需要回到 Linux 内核的引导协议。

从[文档](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst)中可以了解到，引导程序必须把内核加载到内存，填充内核设置头中的一些字段，然后把控制权交给内核代码。内核映像以一个传统的引导扇区开头，后面紧跟着实模式的设置代码。映像的这一早期部分包含一个特殊的结构，称为内核设置头(kernel setup header)。它位于距内核映像起始处 `0x01F1` 的偏移位置，其中的字段描述了内核应当如何被加载和启动。我们可以查看引导阶段的[链接脚本](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld)来确认这个偏移值：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/setup.ld#L70-L70 -->
```linker-script
	. = ASSERT(hdr == 0x1f1, "The setup header has the wrong offset!");
```

内核[设置头](https://github.com/torvalds/linux/blob/master/arch/x86/boot/header.S)分为两部分，第一部分从以下字段开始：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L233-L241 -->
```assembly
	.globl	hdr
hdr:
		.byte setup_sects - 1
root_flags:	.word ROOT_RDONLY
syssize:	.long ZO__edata / 16
ram_size:	.word 0			/* Obsolete */
vid_mode:	.word SVGA_MODE
root_dev:	.word 0			/* Default to major/minor 0/0 */
boot_flag:	.word 0xAA55
```

在 Linux 引导协议中被标记为 `write` 或 `modify` 类型的设置头字段，可以由引导程序来填充。引导程序设置的值要么取自它的配置，要么在引导过程中计算得出。当然，我们不会对内核设置头的所有字段逐一进行完整的描述和解释，而是在研究内核代码的过程中遇到某个字段时，再仔细看看它。

根据 Linux 内核引导协议，内核加载完成后，内存布局如下：

```
              ~                        ~
              |  Protected-mode kernel |
100000        +------------------------+
              |  I/O memory hole       |
0A0000        +------------------------+
              |  Reserved for BIOS     |      Leave as much as possible unused
              ~                        ~
              |  Command line          |      (Can also be below the X+10000 mark)
X+10000       +------------------------+
              |  Stack/heap            |      For use by the kernel real-mode code.
X+08000       +------------------------+
              |  Kernel setup          |      The kernel real-mode code.
              |  Kernel boot sector    |      The kernel legacy boot sector.
X             +------------------------+
              |  Boot loader           |      <- Boot sector entry point 0000:7C00
001000        +------------------------+
              |  Reserved for MBR/BIOS |
000800        +------------------------+
              |  Typically used by MBR |
000600        +------------------------+
              |  BIOS use only         |
000000        +------------------------+

... where the address X is as low as the design of the boot loader permits.
```

可以看到，当引导程序把控制权交给内核时，执行会从内核引导扇区之后的位置开始，也就是地址 `X` 加上引导扇区的长度。`X` 的值取决于内核的加载方式。例如，如果我直接用 [qemu](https://www.qemu.org/) 加载内核，内核映像的起始地址位于 `0x10000`：

```bash
hexdump -C /tmp/dump | grep MZ
00010000  4d 5a 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |MZ..............|
```

如果内核在构建时启用了 `CONFIG_EFI_STUB` 选项(大多数配置都会启用)，内核映像就以 `4D 5A` 字节开头，这一点在内核设置代码的开头就能看到：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L42-L46 -->
```assembly
	.code16
	.section ".bstext", "ax"
#ifdef CONFIG_EFI_STUB
	# "MZ", MS-DOS header
	.word	IMAGE_DOS_SIGNATURE
```

如果你想得到类似的内存转储，可以按以下步骤操作。首先需要构建内核，如果你还不知道如何构建，可以在[这里](https://github.com/0xAX/linux-insides/blob/master/Contributing/linux-contributing-1.md)找到详细的说明。从上面的图中可以看到，`Protected-mode` 内核从 `0x100000` 开始。知道了这个地址，我们就可以在这里设置断点。首先，用下面的命令在 qemu 虚拟机中启动内核：

```bash
qemu-system-x86_64 -kernel ./arch/x86/boot/bzImage \
                   -nographic                      \
                   -append "console=ttyS0 nokaslr" \
                   -s -S
```

虚拟机启动后，我们就可以把调试器连接上去，在入口点设置断点并获取转储：

```bash
gdb vmlinux
(gdb) target remote :1234
(gdb) hbreak *0x100000
(gdb) c
Continuing.

Breakpoint 1, 0x0000000000100000 in ?? ()
(gdb) dump binary memory /tmp/dump 0x0000 0x20000
```

之后你应该就能在 `/tmp/dump` 中找到这份转储了。

如果我们使用 GRUB 2 引导程序来加载 Linux 内核，这个 `X` 地址将是 `0x90000`。我们来看看如何操作并验证这一点。首先需要准备一个包含内核和 GRUB 2 的镜像，为此执行以下命令：

```bash
qemu-img create hdd.img 64M
parted hdd.img --script mklabel msdos
parted hdd.img --script mkpart primary ext2 1MiB 100%
parted hdd.img --script set 1 boot on
LO_DEVICE=$(sudo losetup -f)
sudo losetup -P "${LO_DEVICE}" hdd.img
sudo mkfs.ext2 "${LO_DEVICE}"p1
sudo mkdir -p /mnt/tmp
sudo mount "${LO_DEVICE}"p1 /mnt/tmp
sudo grub2-install \
  --target=i386-pc \
  --boot-directory=/mnt/tmp/boot \
  "${LO_DEVICE}"
sudo cp ./arch/x86/boot/bzImage /mnt/tmp/boot/
sudo umount /mnt/tmp
sudo losetup -d "${LO_DEVICE}"
```

现在可以用我们的镜像运行 qemu 虚拟机：

```bash
qemu-system-x86_64 -drive format=raw,file=hdd.img -m 256M -s -S -no-reboot -no-shutdown -vga virtio
```

用 [gdb](https://sourceware.org/gdb/) 调试器连接上去并设置断点：

```bash
gdb
(gdb) target remote localhost:1234
Remote debugging using localhost:1234
(gdb) hbreak *0x90200
Hardware assisted breakpoint 1 at 0x90200
(gdb) c
Continuing.
```

如果一切操作正确，你会在 qemu 窗口中看到 GRUB 2 的提示符。执行以下命令：

```
set pager=1
set debug=all
linux16 /boot/bzImage
boot
```

在执行 `linux16` 命令的过程中，你会看到这样一行调试信息：

```
relocator: min_addr = 0x0, max_addr = 0xffffffff, target = 0x90000
```

这证实了内核映像将被加载到 `0x90000` 地址处。执行 `boot` 命令时，应当会触发断点。在调试器中执行 `i r` 命令，可以看到我们位于 `0x9020:0x0000`：

```
rip            0x0                 0x0
cs             0x9020              36896
```

与上面 QEMU 的例子一样，我们在这里也可以获取一份内存转储，这次转储到 `0x100000`，以覆盖内核设置代码：

```
(gdb) dump binary memory /tmp/dump 0x0000 0x100000
```

现在可以检查内核映像是否已经在它应在的位置：

```bash
hexdump -C /tmp/dump | grep 00090000
00090000  4d 5a 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |MZ..............|
```

我们可以看到同样的 `MZ` 头，Linux 内核映像正是从它开始的。此外，还可以查看 `0x90200` 地址处的内存，确认那里是内核设置代码的入口点以及内核设置头的第二部分：

```bash
hexdump -C /tmp/dump | grep 00090200
00090200  eb 6a 48 64 72 53 0f 02  00 00 00 00 00 10 00 43  |.jHdrS.........C|
```

如果你在调试器命令行中继续执行 `si` 命令，就可以单步跟踪内核设置代码的早期执行过程。如果退出调试器，你会看到内核加载过程继续进行。

## 内核设置阶段的开始

现在，引导程序已经把 Linux 内核和内核设置代码加载到内存中，填好了头部的各个字段，随后跳转到了相应的内存地址。我们终于进入内核了 🎉

严格来说，内核本身还没有开始运行，目前运行的只是早期的内核设置代码。首先，内核设置部分必须从实模式切换到[保护模式](https://en.wikipedia.org/wiki/Protected_mode)，然后再切换到[长模式](https://en.wikipedia.org/wiki/Long_mode)，配置内核解压器，最后解压内核并跳转过去。内核设置代码从 [arch/x86/boot/header.S](https://github.com/torvalds/linux/blob/master/arch/x86/boot/header.S) 中的 `_start` 符号处开始执行：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L246-L256 -->
```assembly
_start:
		# Explicitly enter this as bytes, or the assembler
		# tries to generate a 3-byte jump here, which causes
		# everything else to push off to the wrong offset.
		.byte	0xeb		# short (2-byte) jump
		.byte	start_of_setup-1f
1:

	# Part 2 of the header, from the old setup.S

		.ascii	"HdrS"		# header signature
```

我们在这里遇到的第一条指令是 [jmp](https://en.wikipedia.org/wiki/JMP_(x86_instruction))，其操作码为 `0xEB`。第二个字节定义了要跳转的偏移量。正如 [Intel® 64 与 IA-32 架构软件开发者手册](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)中所述：

> 目标操作数指定的要么是绝对偏移量(即相对于代码段基址的偏移量)，要么是相对偏移量(即相对于 EIP 寄存器中指令指针当前值的有符号位移)。
>
> -- *Intel® 64 and IA-32 Architectures Software Developer's Manual*, vol. 2A, "JMP—Jump"

如果你以前没见过 `Nf` 这种写法，`1f` 表示代码中接下来出现的第一个标号 `1`。紧跟在这两个字节之后，我们可以看到标号 `1`，它正好位于内核设置头第二部分的开头之前。

在内核设置头的第二部分之后，是以 `start_of_setup` 标号开头的 `.entrytext` 段。这正是程序继续执行的地方：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L544-L547 -->
```assembly
# End of setup header #####################################################

	.section ".entrytext", "ax"
start_of_setup:
```

那么我们是从哪里跳转过来的呢？内核设置代码从引导程序那里获得控制权后，第一条 `jmp` 指令位于已加载内核镜像起始处偏移 `0x200` 字节的位置。Linux 内核引导协议中提到了这一点：

> 内核通过跳转到内核入口点来启动，该入口点位于实模式内核起始处的*段*偏移 0x20 处。
>
> -- *The Linux/x86 Boot Protocol*, "Running the Kernel"

这同样适用于 GRUB 2 引导程序。我们可以在它的[源代码](https://github.com/rhboot/grub2/blob/master/grub-core/loader/i386/pc/linux.c)中看到：

<!-- https://raw.githubusercontent.com/rhboot/grub2/refs/heads/master/grub-core/loader/i386/pc/linux.c#L60-L64 -->
```C
  segment = grub_linux_real_target >> 4;
  state.gs = state.fs = state.es = state.ds = state.ss = segment;
  state.sp = GRUB_LINUX_SETUP_STACK;
  state.cs = segment + 0x20;
  state.ip = 0;
```

这里的 `grub_linux_real_target` 是内核设置代码将被加载到的物理地址。正如我们在[上一节](#引导程序阶段)中看到的，这个地址是 `0x90000`。把它右移四位相当于除以 `16`，从而把物理地址转换为段值——这正是实模式内存分段的工作方式。

接着，GRUB 在开始执行之前，把 `cs` 寄存器所指定的代码段设置为 `segment + 0x20`。为什么是 `0x20` 呢？我们回忆一下，在实模式下，物理地址的计算方式如下：

```
Physical = (cs << 4) + ip
```

当 `segment = 0x9000` 时，设置 `cs = 0x9000 + 0x20 = 0x9020` 且 `ip = 0`，可以得到：

```
Physical = (0x9020 << 4) + 0 = 0x90200
```

这意味着程序从物理地址 `0x90200` 开始执行，这里距离设置代码的加载位置正好偏移 `512` 字节。换句话说，这就是镜像中 `jmp` 指令所在地址的偏移量。

跳转到 `start_of_setup` 标号之后，内核设置代码就进入了实际工作的第一个阶段：

- 统一段寄存器
- 建立有效的栈
- 清空 `.bss` 段
- 转入 C 代码

在接下来的几节中，我们将逐一详细介绍这些步骤。

### 统一段寄存器

阅读 `x86_64` 的 Linux 内核引导协议，我们可以看到：

> 进入时，ds = es = ss 应当指向实模式内核代码的起始处……
>
> -- *The Linux/x86 Boot Protocol*, "Running the Kernel"

这正是我们在 `start_of_setup` 标号之后看到的第一个操作。首先，内核设置代码确保 `ds` 和 `es` 段寄存器指向同一个地址。接着，它使用 `cld` 指令清除[方向标志](https://en.wikipedia.org/wiki/Direction_flag)：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L546-L551 -->
```assembly
	.section ".entrytext", "ax"
start_of_setup:
# Force %es = %ds
	movw	%ds, %ax
	movw	%ax, %es
	cld
```

这两件事都是为了稍后能够正确地清空 [bss](https://en.wikipedia.org/wiki/.bss) 段。从这里开始，我们可以确定 `ds` 和 `es` 段寄存器保存的是同一个值——`0x9000`。

### 设置栈

我们需要为 C 语言环境做好准备。下一步是设置栈。我们来看接下来的几行代码：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L553-L561 -->
```assembly
# Apparently some ancient versions of LILO invoked the kernel with %ss != %ds,
# which happened to work by accident for the old code.  Recalculate the stack
# pointer if %ss is invalid.  Otherwise leave it alone, LOADLIN sets up the
# stack behind its own code, so we can't blindly put it directly past the heap.

	movw	%ss, %dx
	cmpw	%ax, %dx	# %ds == %ss?
	movw	%sp, %dx
	je	2f		# -> assume %sp is reasonably set
```

这里我们比较 `ss` 和 `ds` 寄存器的值，确保两者相等，否则就修正 `ss`。

根据这段代码的注释，只有旧版本的 [LILO](https://en.wikipedia.org/wiki/LILO_(bootloader)) 引导程序才会把这两个寄存器设置为不同的值。因此我们跳过所有“边缘情况”，只考虑 `ss` 寄存器的值等于 `ds` 这一种情况。由于这两个寄存器的值相等，程序会跳转到标号 `2` 处：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L572-L578 -->
```assembly
2:	# Now %dx should point to the end of our stack space
	andw	$~3, %dx	# dword align (might as well...)
	jnz	3f
	movw	$0xfffc, %dx	# Make sure we're not zero
3:	movw	%ax, %ss
	movzwl	%dx, %esp	# Clear upper half of %esp
	sti			# Now we should have a working stack
```

此时，`dx` 寄存器中保存的是栈指针的值，它应当指向栈顶。栈指针的值为 `0x9000`，这是 GRUB 2 引导程序在加载 Linux 内核镜像时设置的。该地址的定义如下：

<!-- https://raw.githubusercontent.com/rhboot/grub2/refs/heads/master/include/grub/i386/linux.h#L34-L34 -->
```C
#define GRUB_LINUX_SETUP_STACK		0x9000
```

下一步，内核设置代码把栈指针向下对齐到四字节边界。这是因为内核设置代码压栈和出栈的都是四字节的值。严格来说，这个操作并不是必需的，但它可以确保所有的栈访问都是对齐的。

如果栈指针小于四(实际上通常意味着它为零)，就会被设置为 `0xFFFC`。这样栈指针就会指向栈段的顶部，而不是零。栈指针对齐之后，栈段和栈指针都有了有效的值，代码就可以安全地切换到 C 了。

从这里开始，内核设置代码就有了一个有效的栈，它从 `0x9000:0x9000` 开始向下增长：

![早期的栈](./images/early-stack.svg)

### BSS 段设置

在内核设置代码切换到 C 代码之前，还必须完成最后两项工作：

- 校验“魔数”签名
- 清零 `.bss` 段

首先来看签名校验：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L588-L589 -->
```assembly
	cmpl	$0x5a5aaa55, setup_sig
	jne	setup_bad
```

这段代码只是将链接器写入的常量 [setup_sig](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld) 与魔数 `0x5A5AAA55` 进行比较。若两者不等，内核设置代码便会报告致命错误并停止执行。这项检查的主要目的是确认当前运行的确实是有效的 Linux 内核设置映像，且已被引导程序加载到正确的位置。

魔数校验通过后，加上段寄存器和栈都已处于正确的状态，剩下的唯一初始化工作便是清零 `.bss` 段。这段内存用于存放静态分配但未初始化的数据，在将控制权移交给内核更高层的初始化代码之前，必须将其清零。

内核设置代码被加载到内存时，并不能保证这片区域已经全部为零。内核设置映像本身也无法保证这片区域的初始内容全为零，因为 `.bss` 段可能会延伸到内核设置代码所加载的内存区域之外。你可以通过计算内核设置代码的大小，并将其与 `__bss_start` 和 `__bss_end` 两个符号的地址进行对比来验证这一点。内核设置代码的大小由内核设置头中的 `setup_sects` 字段决定：

> | 字段            | 值            |
> | --------------- | ------------- |
> | **字段名**      | `setup_sects` |
> | **类型**        | 只读          |
> | **偏移/大小**   | `0x1f1/1`     |
> | **协议版本**    | 全部          |
>
> 设置代码的大小，以 512 字节的扇区为单位。若该字段为 `0`，则实际值为 `4`。
>
> 实模式代码由引导扇区和紧随其后的设置代码组成，其中引导扇区固定占一个 512 字节的扇区。
>
> -- 《Linux/x86 引导协议》，“头部字段详解”，`setup_sects`

在我的构建中，该字段的值为 `31`，因此整个内核实模式部分的大小为 `(31 + 1) * 512 = 0x4000`。使用 [readelf](https://en.wikipedia.org/wiki/Readelf) 工具查看 `__bss_end` 和 `__bss_start` 符号，可以看到这片区域超出了 `0x4000`：

```bash
readelf -a arch/x86/boot/setup.elf | grep "bss"
  [12] .bss              NOBITS          00003f00 004efc 001380 00  WA  0   0 32
   00     .bstext .header .entrytext .inittext .initdata .text .text32 .rodata .videocards .data .signature .bss
   145: 00005280     0 NOTYPE  GLOBAL DEFAULT   12 __bss_end
   169: 00003f00     0 NOTYPE  GLOBAL DEFAULT   12 __bss_start
```

弄清了 `.bss` 段是什么以及内核设置代码为什么要将其清零之后，我们来看看这段内存区域是如何初始化的：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L592-L597 -->
```assembly
	movw	$__bss_start, %di
	movw	$_end+3, %cx
	xorl	%eax, %eax
	subw	%di, %cx
	shrw	$2, %cx
	rep stosl
```

这段代码的主要目标是将 `__bss_start` 到 `_end` 之间的内存区域清零，也就是用零填充。清零操作由 `rep stos` 指令完成。该指令会把 `eax` 寄存器的值写入 `es:di` 指向的目标位置，这也正是我们在内核设置代码一开始就统一 `ds` 和 `es` 寄存器值的原因。`rep` 前缀则根据 `cx` 寄存器的值指定 `stos` 指令的重复次数。

为了清零这段内存，我们首先设定它的边界：从 [__bss_start](https://github.com/torvalds/linux/blob/master/arch/x86/boot/setup.ld) 到 `_end + 3`。之所以给 `_end` 地址加上 `3` 字节，是因为我们要以双字为单位写入零，也就是每次写入四个字节。加上三个字节可以确保之后除以四时，内存区域末尾不足四字节的部分仍然能被覆盖。设定好内存区域的边界，并用 `xor` 指令将 `eax` 清零后，就由 `rep stosl` 来完成清零工作。

这段代码执行的结果是，从 `__bss_start` 到 `_end` 的整片内存都被写入了零。正如前面 `readelf` 的输出所示，这些符号都是设置段内的偏移量。在我们的例子中，内核映像被加载到物理地址 `0x90000`，因此这些符号对应的地址为：

- __bss_start - `0x90000 + 0x3f00 = 0x93F00`
- __bss_end - `0x90000 + 0x5280 = 0x95280`

下图展示了设置映像、`.bss` 段以及栈区域在内存中的布局：

![bss](./images/early-bss.svg)

> [!IMPORTANT]
> `__bss_start` 和 `__bss_end` 的地址在你的机器上可能有所不同，并取决于 Linux 内核的版本。

### 跳转到 C 代码

到这里，我们已经初始化了[栈](#设置栈)和 [.bss](#bss-段设置) 段。最后一条汇编指令是跳转到 C 代码：

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/boot/header.S#L600-L600 -->
```assembly
	calll	main
```

`main()` 函数位于源代码文件 [arch/x86/boot/main.c](https://github.com/torvalds/linux/blob/master/arch/x86/boot/main.c) 中。

那里发生了什么，我们将在下一部分中看到。

## 结论

关于 Linux 内核内幕的第一部分到此结束。如果你有任何问题或建议，欢迎在 X 上联系我 - [0xAX](https://twitter.com/0xAX)，或者给我发[邮件](mailto:anotherworldofworld@gmail.com)，也可以直接创建一个 [issue](https://github.com/0xAX/linux-insides/issues/new)。在下一部分中，我们将看到 Linux 内核设置过程中执行的第一段 C 代码，以及 `memset`、`memcpy` 等内存例程的实现、早期控制台的实现与初始化，等等。

**如果你发现文中描述有任何问题，请提交一个 PR 到 [linux-insides-zh](https://github.com/hust-open-atom-club/linux-insides-zh) 。**

## 相关链接

以下是阅读本部分时可能对你有帮助的链接：

- [Intel 80386 programmer's reference manual 1986](http://css.csail.mit.edu/6.858/2014/readings/i386.pdf)
- [Minimal Boot Loader in Assembler with comments](https://github.com/Stefan20162016/linux-insides-code/blob/master/bootloader.asm)
- [8086](https://en.wikipedia.org/wiki/Intel_8086)
- [80386](https://en.wikipedia.org/wiki/Intel_80386)
- [Reset vector](https://en.wikipedia.org/wiki/Reset_vector)
- [Real mode](https://en.wikipedia.org/wiki/Real_mode)
- [Linux kernel boot protocol](https://github.com/torvalds/linux/blob/master/Documentation/arch/x86/boot.rst)
- [Ralf Brown's Interrupt List](https://wiki.osdev.org/Ralf_Brown%27s_Interrupt_List)
- [Power supply](https://en.wikipedia.org/wiki/Power_supply)
- [Power good signal](https://en.wikipedia.org/wiki/Power_good_signal)

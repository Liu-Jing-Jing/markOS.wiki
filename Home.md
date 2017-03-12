Welcome to the markOS wiki! 在这儿记录OS的学习笔记

# 信息：差异的集合

    软件的本质就是二进制，而二进制编辑器就能帮我们做出任何二进制文件。什么windows、什么宇宙飞船的软件、什么病毒、什么office、什么机密文件、什么数不清的电子书，一切的一切都是二进制，真是太神奇了，无穷无尽的二进制组合无穷无量的信息，需要的仅仅是组合，因为本质上都是01，太神奇了。

    而这些组合又创造了无穷无尽的新东西，什么人工智能，什么大数据，最终在跑的还是二进制，而最终发现了非二进制世界的东西，不可以思议。

    给你一个铺满无数的二进制01的无限平面，你随手这么一挥，说不定打乱的01组合按顺序排好后就是什么前无古人后无来者的伟大软件或者是什么蕴藏着宇宙起源的神秘信息。所以不要对那些什么高清照片抱有神秘感，理论上只要有了二进制编辑器，你能造一切，理论上。

# 初次体验汇编程序
- DB指令，用来定义一字节。可代替BZ.exe，可以说DB创造无数01文件，汇编里的二进制编辑器，注意加上0x表示十六进制。
- RESB（reserve byte）命令定义 若干个0x00，相当于填充许多占位符
- MOV AL, BYTE [BX] AX\CX\DX\SP不能用来指定内存地址，BX\BP\SI\DI可以用寄存器来指定内存地址

# 学习笔记01：汇编语言入门
- 2880个扇区，一个软盘的容量为1440KB，每一个扇区有512个字节。第一个扇区称为启动扇区。计算机读写软盘时以512字节为单位读写。
- IPL：全称initial program loader。启动扇区只有512字节，放不下一个完整的操作系统，所以需要将加载程序放到boot sector中
- 第一个扇区作为启动扇区的标志是512字节的最后两个字节(511和512)必须是0x55 0xAA

- [ipl.asm代码](https://github.com/Liu-Jing-Jing/markOS/blob/master/helloOS.asm)

>> entry:

>> MOV		AX,0			; 初始化寄存器

>> MOV		SS,AX

>> MOV		SP,0x7c00

>> MOV		DS,AX

>> MOV		ES,AX


>> MOV		SI,msg


>> putloop:

>> MOV		AL,[SI]

>> ADD		SI,1			;

>> CMP		AL,0

>> JE		fin

>> MOV		AH,0x0e			;

>> MOV		BX,15			;

>> INT		0x10			;

>> JMP		putloop



>> fin:

>> HLT					; CPU休眠的指令

>> JMP		fin			; 无限循环, 所以字符串才能显示在屏幕上


MOV AL, BYTE [SI]可以省略BYTE，因为AL寄存器是低位单字节的

ADD加法指令:
>  ADD SI, 1

> 相当于C语言语句SI = SI + 1

CMP比较指令(compare)
JE条件跳转指令(jump if equal)
>  CMP AL, 0

>  JE fin  // fin是一个标号，表示的含义是finish

> 相当于C语言语句if(AL == 0) {goto fin;}

INT中断指令(interrupt)


# CPU的寄存器
16位CPU（16位数据宽度的）

AH&AL＝AX(accumulator)
>累加寄存器,常用于运算;在乘除等指令中指定用来存放操作数,另外,所有的I/O指令都使用这一寄存器与外界设备传送数据.

CH&CL＝CX(count)
>\#计数寄存器,常用于计数；常用于保存计算值,如在移位指令,循环(loop)和串处理指令中用作隐含的计数器.

DH&DL＝DX(data)
>数据寄存器,常用于数据传递.

BH&BL＝BX(base)：基址寄存器,常用于地址索引；

他们的特点是,这4个16位的寄存器可以分为高8位:AH,BH,CH,DH.以及低八位：AL,BL,CL,DL.这2组8位寄存器可以分别寻址,并单独使用.
另一组是指针寄存器和变址寄存器,包括：

SP（Stack Pointer）
>堆栈指针,与SS配合使用,可指向目前的堆栈位置；

BP（Base Pointer）
>基址指针寄存器,可用作SS的一个相对基址位置；

SI（Source Index）
>源变址寄存器可用来存放相对于DS段之源变址指针；

DI（Destination Index)
>目的变址寄存器,可用来存放相对于 ES 段之目的变址指针.

      CPU内部的段寄存器：
>     ES(Extra Segment Register)
>     附加段寄存器，其值为附加数据段的段值；

>     CS(Code Segment Register)
>     代码段寄存器其值为代码段的段值；
    
>     SS(Stack Segment Register)
>     堆栈段寄存器，其值为堆栈段的段值；
    
>     DS(Data Segment Register)
>     数据段寄存器，其值为数据段的段值；    

>     FS(Extra Segment Register)
>     附加段寄存器，其值为附加数据段的段值；
    
>     GS(Extra Segment Register)
>     附加段寄存器，其值为附加数据段的段值。

***
    32位CPU所含有的寄存器有：

    4个数据寄存器(EAX、EBX、ECX和EDX)

    2个变址和指针寄存器(ESI和EDI) 2个指针寄存器(ESP和EBP)

    6个段寄存器(ES、CS、SS、DS、FS和GS)

    1个指令指针寄存器(EIP) 1个标志寄存器(EFlags)



# BIOS简介(basic I\O system)
- BIOS在出厂时就组装在电脑里的ROM单元，包含很多常用的程序
- 最新的BIOS的功能非常多，比如设置图像。利用INT指令可以调用BIOS内的函数
- INT 0x10 就是调用BIOS的第十六号函数，它的功能是控制显卡

```
举例：显示一个字符
; 将要显示的信息hello, world
msg:
DB 0x0a, 0x0a
DB "hello, world"

MOV SI, msg

putloop:
MOV		AL,[SI]
ADD		SI,1    ; 继续下一个字符
CMP		AL,0
JE		fin
MOV		AH,0x0e ;显示一个字
MOV		BX,15   ;设置字符的颜色
INT		0x10	;调用显卡BIOS函数, 控制显卡
JMP		putloop
	
fin:
HLT ; CPU休眠的指令
JMP fin
```

关键命令，控制显卡
>INT		0x10	;调用显卡BIOS函数, 控制显卡

## 切换画面模式
```
MOV		AL,0x13	;VGA 8位显示模式.代表320*200 8bit色彩模式
MOV		AH,0x00 ;设置AH=0x00后，调用显卡BIOS函数。切换显示模式
INT		0x10    ;配置好之后。调用这个显卡BIOS函数。开始控制
; 进入32位模式
```
## 操作显卡（函数放在BIOS服务集里面也就是函数集合）

- 本质上和操作其他硬件设备是一样的--显卡就是一个对象
- 对象就是数据结构（比如结构体套结构体）
- 操作显卡就是操作数据结构--也就是函数
http://wiki.osdev.org/BIOS 页面：可以理解INT的含义


> To an extent, the BIOS functions are organized by interrupt number:
> INT 0x10 = Video display functions (including VESA/VBE)
> INT 0x13 = mass storage (disk, floppy) access
> INT 0x15 = memory size functions
> INT 0x16 = keyboard functions

## C语言源码的编译和汇编的链接过程
- GCC编译器将C语言文件编译成gas式的汇编语言
- 然后再通过编译器生成asm文件和obj目标文件。
- 只能用汇编命令对BIOS的显卡设置，而C语言不能设置。所以obj文件头部必须使用汇编语言
- 把上述汇编命令利用nasm编译器编译成obj文件，然后和C语言生成的obj文件链接在一起
- 最后利用nasm编译器编译生成ipl.bin文件.利用copy命令简单的把C和汇编链接的sys文件和ipl.bin结合起来
- 保存显卡的显示信息在内存中。如这个repo代码[保存在地址0x0ff0-0ffa中](https://github.com/Liu-Jing-Jing/markOS/blob/master/asmhead.asm)
- 另外在C语言中可以利用指针指向显存的地址。来修改其内容。
- int i = 0xa0000; char * p = i; *p = 颜色代码(显存的起始地址由下图可知)

- 8bit 色彩模式下的颜色对应
```
 0:黑色 1:亮红色 2:亮绿色 3:亮黄色 4:亮蓝色 5:亮紫色 6:浅蓝色 7:白色 8:亮灰色
 9:暗红色 10:暗绿色 11:暗黄色 12:暗青色 13:暗紫色 14:浅暗蓝 15:暗灰色
```
![参考内存分布图](https://raw.githubusercontent.com/Liu-Jing-Jing/markOS/master/old%20files/map.png)
![](https://raw.githubusercontent.com/Liu-Jing-Jing/markOS/master/old%20files/map2.png)



输出ipl.lst反汇编文件
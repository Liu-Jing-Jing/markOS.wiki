Makefile是很智能的，它会遍历生成，如果你直接输入make -r helloos.img会中途生成helloos.bin

make -r helloos.img，因为make.exe自动检测到已经生成了，而且，helloos.img的依赖文件没有发生修改，这个是很智能的一件事：确实如此

我们把输出显示改一下，再试一试。我们不需要删除生成的文件，因为make新生成的文件回覆盖原来的

增加make命令的默认动作，当执行不带参数的make时，就相当于执行"make img"命令
> default: /make.exe img

代替bat批处理文件
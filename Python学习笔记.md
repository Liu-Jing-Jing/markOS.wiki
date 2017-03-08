# Linux下搭建开发环境
- SSH连接Windows下的Linux虚拟机
- SecureCRT工具
- iPython的安装，支持tab的自动补齐。安装命令[sudo apt-get install ipython]()
- 3.4中中print要加括号调用。2.7可以直接使用print "hello"

- Eclipse中配置开发环境。使用install new software菜单安装[PyDev](www.pydev.org/updates)

# Python的文件类型
1.py源文件通过 Python解释器转换为字节码文件

2.Python解释器继续处理字节码文件 转为计算机能够处理的 二进制文件

3.载入内存中的二进制文件，然后执行

4.打印运行结果到屏幕上

# 字节码文件
```
命令: python -m py_compile hello.py
命令: python -O -m py_compile hello.py
```
- pyc文件（对比py源文件，提高程序的加载速度。运行效率是相同的，没有变化）
- pyo文件（是优化编译的pyc文件）
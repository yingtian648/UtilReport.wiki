反编译工具使用指导：
1.将apk更改后缀名为.rar或者zip,解压后取出classes.dex放入dex2jar-0.0.9.15中。
2.在命令行下进入dex2jar目录，输入：dex2jar.bat  classes.dex回车会生成一个classes_dex2jar文件。
3.打开jd-gui-0.3.5.windows中的jd-gui.exe运行，点“File”打开classes_dex2jar，搞定。
**cat** 是一个 Unix-like 系统上的常用工具，用来查看文本、将文本的内容输出。而 cat 是 concatenate （拼接）的缩写，因为其最初的用途便是将多个文件的内容拼接在一起。

## 用法
查看文本、将文本的内容输出：

    >> cat file.txt
    This is a line inside file.txt

拼接文本：

    >> cat file1.txt file2.txt file3.txt
    This is a line inside file1.txt
    This is a line inside file2.txt
    This is a line inside file3.txt

cat 还可以用来将标准输入转换到标准输出，这种用法通常会带参数使用：

    >> echo 'text' | cat
    text

## 常用参数
* -s：将多个空白行压缩成一行
* -n：显示行号

## See also
[[tac]]  
[[Unix-like 系统上的常用工具及 Shell builtin 命令]]
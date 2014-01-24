**cat** 是一个 [[Shell Scripting]] 中的常用命令，常用于查看文本、将文本的内容输出。但实际上，cat 的本意是 concatenate （拼接），用来将多个文件的内容拼接在一起。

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
[[Shell Scripting]]
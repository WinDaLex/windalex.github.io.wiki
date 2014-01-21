**echo** 是一个 Shell 上十分常用的 built-in 命令，通常被用来输出文本信息到屏幕上或文件中。

## 用法
在 echo 后面接上要输出的内容，echo 会将参数以空格隔开输出，并在末尾加上一个换行。例如：

    > echo hello world
    hello world
    > echo  hello   world
    hello world

如果要输出空白字符或某些特殊字符，就需要用双引号或单引号，将整个字符串作为一个参数传给 echo 命令。例如：

    > echo "hello  world "
    hello  world
    > echo 'hello  world '
    hello world

而双引号和单引号的区别就是，双引号中可以使用变量，而单引号中不行。例如：

    > echo "$SHELL"
    /bin/bash
    > echo '$SHELL'
    $SHELL

另外，大多数 Shell 的 echo 命令支持三个参数，分别是
* -n：末尾不输出换行
* -e：允许反斜杠转义字符
* -E：禁止反斜杠转义字符（默认）

不同版本的 Shell 对参数的支持不尽相同，具体情况还是要翻阅文档。

## See also
Shell 还有另一个常用于输出的命令，请见 [[printf]]。

## References
[Wikipedia：echo (command)](http://en.wikipedia.org/wiki/Echo_(command\))
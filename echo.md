**echo** 是一个 Shell 上十分常用的 built-in 命令，通常被用来输出文本信息到屏幕上或文件中。

## 用法
在 echo 后面接上要输出的内容，echo 会将参数以空格隔开输出，并在末尾加上一个换行。例如：

    echo hello world
    echo  hello   world

都可以输出结果 `hello world\n`。

如果要输出空白字符或某些特殊字符，就需要用双引号或单引号。

    echo "hello  world "
    echo 'hello  world '

会输出 `hello  world \n`。被引号包含的部分其实是被 Shell 当成了一个参数，传递给 echo 命令。而双引号和单引号的区别就是，双引号中可以使用变量，而单引号中不行。如下：

    > echo "$SHELL"
    /bin/bash
    > echo '$SHELL'
    $SHELL

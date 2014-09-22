**Git** 是一种版本控制系统，不同与其他主流的集中式版本控制系统，如 CVS，SVN 等，Git 是分布式的，因此几乎所有操作都可以在本地离线完成。它是由著名的 Linux 内核开发者 Linus 
Torvalds 开发的，最初就是为了管理 Linux 内核开发而设计的。

相对于其他版本控制系统，Git 具有许多强大的功能和工具，但因此也有较复杂的学习曲线。鉴于 Git 强大的能力，大量的开源项目使用 Git 作为主要的版本控制系统，还有非常出名的开源平台 [[ Github ]]，就是以 Git 为核心搭建的。

## Pros & Cons

\+ 快速  
\+ 分布式  
\+ 本地  
\+ 快照  
\+ 轻量级分支

\- 复杂的学习曲线

## Tips

### 命令自动补全

Git 默认无法像其他命令行工具一样，用 tab 键自动补全或给出建议，但其实 Git 有提供自动完成脚本，需要自己手动将脚本加载到 Shell 中。步骤如下：

1. 下载 Git 的源码。
2. 在 contrib/completion 目录中，可以看到几个后缀不同的文件。根据 Shell 的类型，下载对应后缀的文件。例如：使用的是 Bash，则下载 git-completion.bash 文件。
3. 将该文件放在 HOME 目录下，最好在前面加个点变成隐藏文件，即 `cp git-completion.bash ~/.git-completion.bash`。
4. 让 Shell 自动加载该脚本，即在 .bashrc 或 .bash_profile 中添加一行 `source ~/.git-completion.bash`。

## Reference

* [git - the simple guide](http://rogerdudler.github.io/git-guide/)：短小精悍的 Git 入门教程，介绍最基本的 Git 命令和原理，快速上手 Git。
* [Git Reference](http://gitref.org/)：针对 Git 的命令逐一进行讲解，有详细的说明和示例。
* [Pro Git](http://git-scm.com/book)：相对于 Git Reference 更为详细，Git 进阶书籍。
* [Githug](https://github.com/Gazler/githug)：Git 游戏，在实践中掌握 Git。
**Git** 是一种版本控制工具，是由著名的 Linux 内核开发者 Linus Torvalds 为了管理 Linux 内核开发而设计的。

与其它主流的版本控制工具（如 CVS，SVN 等）不同，Git 是分布式的，几乎所有操作都不需要联网就可以完成。

相对于其他版本控制工具（如 CVS、SVN 等），Git 有很大的不同，有许多更为强大的特性和功能，但因此也有较复杂的学习曲线。鉴于 Git 强大的能力，大量的开源项目使用 Git 作为主要的版本控制系统，还有非常出名的开源平台 [[ Github ]]，就是以 Git 为核心搭建的。

## Feature

### 分布式的版本控制系统

不同于常用的 CVS、SVN 等其他主流版本控制系统，Git 最明显的特点就是分布式，这意味着在每台工作的电脑上，都存有一份所有文件和版本信息的拷贝。因此，Git 不必太担心主服务器的单点故障，也因此，Git 大部分操作完全可以在本地完成，只需要在联网的时候提交到远程服务器即可。

### 保存文件的快照，而不是变化

除此之外，Git 存储所有历史文件的方式和其他的版本控制系统也不一样。大多数版本控制只记录每次文件的修改，而 Git 则储存了所有历史文件的快照，即一个文件即使只修改一行数据，Git 就需要生成一个新的快照来记录该新文件。表面上这种做法耗时耗力，但实际上，一个项目中，文件很可能被大幅度修改，修改的内容并没有比文件本身小多少。而这样的方式，给 Git 的带来好处是，无论要回退到多久之前的版本，对 Git 来说都一样。而对其他版本控制系统来说，则要回退大量的补丁，速度相当的慢。

### 轻量级的分支

快照的存储方式还给 Git 带来一个最大的特点，也是 Git 的杀手锏，就是它的轻量级分支。不同于其他版本控制系统，建立一个分支需要大量的时间，Git 要建立一个分支是非常快的。因为 Git 分支的实现原理本质是一个 DAG（有向无环图），所有的文件可以看作一个目录树，而每次 commit 是一个指向根目录的指针，每个分支又是一个指向 commit 的指针。因此，新建一个分支对 Git 来说，就是新建一个文件，向该文件写入 commit 的哈希值（只有几十个字符长度），这样简单的操作罢了。

## Pros & Cons

\+ 快速  
\+ 分布式  
\+ 本地  
\+ 快照  
\+ 轻量级分支

\- 复杂的学习曲线

## Usage

在 Git 中，文件有四种状态，分别是：untracked，unmodified，modified，staged。

要想对项目进行版本控制，首先，需要对项目文件进行跟踪。跟踪文件发生变化之后，可以将文件暂存。这时候，文件会进入暂存区。可以多次执行命令将修改过的文件放入暂存区后，执行一次提交更新的命令，所有变化便会被提交到版本库中。

这过程中，涉及到 Git 最常用的两个命令有 git add、git commit。除此之外，git init、git clone、git rm、git mv 等命令也是在这过程中可能用到的。

当涉及 Git 的分支功能时，还有 git branch、git checkout 等常用命令。

而当涉及 Git 的远程仓库时，还需要用到 git push、git pull、git fetch 等命令。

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
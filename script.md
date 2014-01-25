**script** 命令是一个 Unix 上用来记录终端会话的小工具。只要使用 script 把终端会话记录在文件中，就可以使用 [[scriptreplay]] 命令来进行回放。

## Example
### 录制与回放终端会话
录制终端会话：

    % script -t 2> timingfile
    Script started, file is typescript
    % ls
    <etc, etc>
    % exit
    Script done, file is typescript

进行回放：
    % scriptreplay timingfile

### 实时广播
使用 -f 参数可以进行实时广播：

    % mkfifo foo; script -f foo

接收广播：

    % cat foo

## See also
[[scriptreplay]]
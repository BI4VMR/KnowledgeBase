<!-- TODO


# 参数与状态码
进程与程序内部的方法调用类似，启动进程时可以传入一些参数表示

main(String args)

args 是外部传入的参数



如果 `main()` 方法正常运行完毕，JVM将会向系统发送进程状态码"0"；如果其在运行过程中发生错误，导致进程异常终止，JVM将会向系统发送进程状态码"1"。

Linux系统中的环境变量 `$?` 即代表前一个任务的返回值，我们在Shell中运行以上代码，并查看返回值：

```text
# 编译并运行示例程序
[root@Fedora ~]$ java FirstDemo.java
Hello World!

# 读取上一个进程的状态码
[root@Fedora ~]$ echo "$?"
0
```

除了正常顺序运行的逻辑外，我们还可以根据需要，在代码中的任意位置调用 `System.exit(int code)` 方法终止主进程，并配置自定义的状态码"code"。



# 调用外部程序


Java 提供以下两种方式与外部进程交互。

简单方式：`Runtime.getRuntime().exec("<命令语句>")`。
高级方式：`processBuilder.exec("<命令语句>")`。

Runtime
该方法只能接受完整的字符串，如果含有特殊字符，不推荐使用。

高级可配置
process builder

process的exception仅在命令不存在等情况下出现，如果命令本身报错，不会抛出，需要根据状态码决定执行结果。


这里的方向很容易混淆。关键在于：Process 的流和 ProcessBuilder 的重定向，是从两个不同的角度命名的。

两套 API，两个视角
API	命名角度	实际对应子进程的
process.getOutputStream()	父进程（Java）	stdin（Java 写入，子进程读取）
process.getInputStream()	父进程（Java）	stdout（子进程写出，Java 读取）
process.getErrorStream()	父进程（Java）	stderr
ProcessBuilder.redirectInput(...)	子进程	stdin
ProcessBuilder.redirectOutput(...)	子进程	stdout
ProcessBuilder.redirectError(...)	子进程	stderr
你的理解适用于 Process 上的 getInputStream() 和 getOutputStream()。但 ProcessBuilder.redirectXxx 是从子进程的角度命名的。



必须消费输出流： 操作系统的进程输出缓冲区有限（通常 4KB~64KB），如果 Java 端不及时读取 getInputStream() / getErrorStream()，缓冲区满后子进程会被阻塞，表现为"卡住不动"。



操作系统的管道缓冲区大小是有限的（通常为 64KB）。

    如果子进程在运行过程中往 stderr 打印了大量的错误或日志（比如某个库输出了很多警告），而你的 Java 代码完全没有去读取或消费 stderr。

    一旦 stderr 的 64KB 缓冲区被写满，子进程就会被操作系统挂起（Block）。

    子进程挂起后，它就不会再向 stdout 写入任何数据，导致你的 stdout 永远读不到末尾（EOF）。

    结果就是：程序死锁，双方都在等对方。



waitFor()卡住：

            Process process = new ProcessBuilder(command)
                    .redirectErrorStream(true)
                    .start();
            process.waitFor();
            text = BaseIOUtil.readAllAsText(process.getInputStream(), selectCharset(charset));

如果命令的错误输出或标准输出缓冲满，则必须进行读取消耗它们，否则waitFor等待缓冲清空，会导致死锁。
            Process process = new ProcessBuilder(command)
                    .redirectErrorStream(true)
                    .start();
            text = BaseIOUtil.readAllAsText(process.getInputStream(), selectCharset(charset));
            process.waitFor();

如果只想要状态码不想要日志，可以将输出全部丢弃。

                    .redirectOutput(ProcessBuilder.Redirect.DISCARD)
                    .redirectError(ProcessBuilder.Redirect.DISCARD)
                    .start();

java 9新增，java8需要手动创建

String nullDevice = System.getProperty("os.name").toLowerCase().contains("win") ? "NUL" : "/dev/null";
redirectOutput

重定向不能在start之后再设置



转义与引号

命令行中的转义是给shell看的，例如

cat "test file.txt"

这里我们为了确保带有空格的文件名能够正确传递，所以需要加上引号。shell将命令与参数传递给子进程时会去除引号与转义，子进程收到的参数列表为 cat test file.txt ，不包括引号。

当我们使用process时，需要将命令与参数拆分为数组，并确保其中没有转义符号与引号。


有时我们需要执行用户输入的完整语句，

要么提示用户不要输入带有转义与引号的语句
要么拆分参数过程中需要去掉引号与转义
确保传给process的数组中不含shell语义

在部分较为复杂的场景中，有些命令是传给本机进程的，有些命令是传给远程设备的，例如

在远程主机执行命令：ssh q@2 cat "test file.txt"
在 ADB 设备执行命令：adb shell cat "test file.txt"


此时本地执行的命令应当消解转义，远程执行部分应当保留，如果我们对整个语句进行拆分就会变成本地执行 adb shell cat，然后执行"test file.txt"，与预期不符。


-->


# 疑难解答
## 索引

<div align="center">

|       序号        |                                摘要                                |
| :---------------: | :----------------------------------------------------------------: |
| [案例一](#案例一) | ProcessBuilder 在类 Unix 平台工作正常，但在 Windows 平台执行错误。 |

</div>

## 案例一
### 问题描述
同一个 ProcessBuilder 语句在类 Unix 平台工作正常，但在 Windows 平台参数拆分不符合预期。

### 问题分析
在类 Unix 平台上，启动子进程的系统调用 `execve` 参数为数组。Java 侧按照 ProcessBuilder 命令数组的顺序原样传递每个参数到子进程，二者是一致的，因此没有出错。

在 Windows 平台上，启动子进程的系统调用 `CreateProcessW` 参数为命令行字符串。Java 侧先为 ProcessBuilder 命令数组中包含空格的元素添加双引号，再添加空格拼接为命令语句传递给子进程，防止元素内容空格与分隔符空格产生歧义。

若我们的命令语句本身包含双引号，就会与 Windows 平台的参数处理方式产生冲突，导致解析结果混乱。

假如我们想要通过 Java 执行以下命令：

```text
adb shell touch "/sdcard/test file.txt"
```

目标文件名称为 `test file.txt`，为了确保空格不被当作分隔符，我们必须为整个文件路径加上双引号。该语句对应的 ProcessBuilder 写法为：

```java
ProcessBuilder("adb", "shell", "touch \"/sdcard/test file.txt\"")
```

在类 Unix 平台上，该语句消解 Java 转义符号后为 `adb shell touch "/sdcard/test file.txt"`，ADB 进程收到的参数与预期一致，因此不会出错。

在 Windows 平台上，`adb` 和 `shell` 不包含空格，Java 不会特殊处理它们，`touch "/sdcard/test file.txt"` 包含空格，Java 将会为其添加双引号，ADB 进程接收到的参数变为 `"touch "/sdcard/test file.txt""`；ADB 调用 MSCRT 方法解析参数，双引号被丢弃；Android Shell 看到的命令变为：`touch /sdcard/test file.txt`，最终导致语义错误。

### 解决方案
如果我们需要在 Windows 平台上远程执行 Unix Shell 命令，可以使用单引号包裹带有空格的路径，例如：

```java
ProcessBuilder("adb", "shell", "touch \'/sdcard/test file.txt\'")
```

MSCRT 不会识别与处理单引号，因此不会导致混乱。

除此之外，我们还可以为双引号添加转义符号，MSCRT 不会清除转义双引号：

```java
ProcessBuilder("adb", "shell", "touch \\\"/sdcard/test file.txt\\\"")
```

这种方式与 Java 字符串转义混合后可读性较低，不推荐使用。

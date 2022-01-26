# 从 Github/Gitee 到 本地配置运行
首先，要开始您必须安装 Python，此源码运行在 Python3 的基础之上。若您所使用的的是 Python2 请访问 Python 的官网 ([https://python.org](https://python.org)) 下载 Python3 并安装。源码在 Python3.9.5 的编译器下编写，故推荐的版本为 Python3.9.5。在后续的测试中实测 Python3.6-3.8 均可以运行此项目。

现在克隆 PythonDoSign 的 main 分支中的所有代码，这一步详细大家都很内涵，直接下载即可。将源码解压到您想要的目录（以下我们均成为“项目目录”），并将控制台切换到那个目录。

注意：接下来的步骤在配置好 Python 的运行环境上，否则可能会报错。

使用控制台命令 `Python -m pip install -r requirements.txt`来进行安装源码所需要的支持库。

若安装时出现报错，请查询是否有连接互联网以及Python环境是否正确。

# 简单的配置修改
进入项目目录中的 Tasklist 子目录。目录中将会有一个名为 Template.json 的 json文件，这个文件是任务的模板文件。而此类文件我们称为“任务文件”，打开此 json文件 ，您将会看到如下内容：

```
[
  {
    "TaskName": "这里是任务的任务1名",
    "TaskPlugin": "对于 Plugins 下的签到py代码",
    "TaskMark": "任务的备注",
    "TaskRunTime": "使用 Cron表达式 定时任务",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
  },
  {
    "TaskName": "这里是任务的任务2名",
    "TaskPlugin": "对于 Plugins 下的签到py代码",
    "TaskMark": "任务的备注",
    "TaskRunTime": "使用 Cron表达式 定时任务",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
  }
]
```
任务信息以 json格式 写在 任务文件 中。json数据大致结构为：一个列表中有若干个字典，每个字典就是一个任务，所以一个 任务文件 可以有理论上无数个任务。

您还可以复制若干个这样的文件在此目录中，程序会在一开始逐一读取此目录下所有的 任务文件 ，并读取 任务文件 中的任务数据。

现在我们来修改任务文件。

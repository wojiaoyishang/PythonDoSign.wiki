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
    "TaskID": "用于标志的ID",
    "TaskMark": "任务的备注",
    "TaskRunTime": "使用 Cron表达式 定时任务",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
  },
  {
    "TaskName": "这里是任务的任务2名",
    "TaskPlugin": "对于 Plugins 下的签到py代码",
    "TaskID": "用于标志的ID",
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

我们单挑出一个 任务数据 。

```
{
    "TaskName": "这里是任务的任务1名",
    "TaskPlugin": "对于 Plugins 下的签到py代码",
    "TaskMark": "任务的备注",
    "TaskRunTime": "使用 Cron表达式 定时任务",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
}
```

其中对应的键(Key)解释如下：

```
Taskname -- 这个是必要键，不可以省略。主要是标志任务的名称。
TaskPlugin -- 这个是必要键，不可以省略。用于规定此任务应该使用那个插件来执行，插件的相关说明会在稍后提到。
TaskMark -- 这个是必要键，不可以省略。用于备注此任务，若没有备注请留空。
TaskRunTime -- 这个是必要键，不可以省略。设定任务的运行时间，使用的是 Cron表达式 ，Cron表达式可以在 https://www.bejson.com/othertools/cron/ 在线生成
Data -- 这个是必要键，不可以省略。是个字典，字典内的内容应插件而异
```

比如我们可以修改配置文件成这样：

```
[
  {
    "TaskName": "我的第一个测试任务",
    "TaskPlugin": "Template",
    "TaskMark": "只是一个测试任务",
    "TaskRunTime": "1/1 * * * * ?",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
  }
]
```

不出意外（且在您未修改其它代码的情况下），会每隔一秒输出这样的内容：
![](https://user-images.githubusercontent.com/29517680/151097776-d101694f-3d80-484e-a8a5-9f3c0eaaea7a.png)

# 插件的编写与使用

这一块我们会讲解关于插件的设定，这关系到 任务数据 中的 "TaskPlugin" 键。比如上面我们测试的 任务数据 调用的是我们的 Template 插件。“Template 插件”是一个用于二次开发的模板插件。进到项目目录中的 Plugins 文件夹，您将会看到一个名为 “Template.py” 的文件，这个文件便是 Template 插件。任务数据 中所使用的 "TaskPlugin" 键的值(value)用的是 Plugins 文件夹 下的插件文件名。

比如：我有个插件叫做 “BiliBili.py” ，那么我的任务数据应该这样写：

```
[
  {
    "TaskName": "BiliBili任务",
    "TaskPlugin": "BiliBili",
    "TaskMark": "BiliBili",
    "TaskRunTime": "1/1 * * * * ?",
    "Data": {
      "cookie": "任务所需要的数据，因任务而定"
    }
  }
]
```

现在我们打开插件模板文件，查看里面的内容：

![image](https://user-images.githubusercontent.com/29517680/151098450-0b8f352d-3b7c-446f-8d0f-b146199576ec.png)

一个插件要有最基本的四个信息：

```
PLUGIN_NAME = "这是模块的名称"
PLUGIN_DESCRIPTION = "这里是模块的介绍"
PLUGIN_VERSION = "v1.0.1"
PLUGIN_AUTHOR = "作者名字"
```

模板中必须要有一个 main() 函数，在程序运行任务时会调用此 main() 函数。main() 函数收到任务数据，其对应如下：

![image](https://user-images.githubusercontent.com/29517680/151098760-a3c1b759-4766-4f42-8702-9c59c327c415.png)

返回值为了符合主程序设定，所以有一定的规范：

![image](https://user-images.githubusercontent.com/29517680/151098938-670add04-eb89-4439-b151-55e744dbf5fa.png)

这里需要说明一下 NotNext 的作用，如果 NotNext没有提供或者提供 False，将会执行 项目目录/Module 中的 taskReturnProcessor.py文件 中的 main() 函数。这个是默认任务结束后的数据处理方法。

若您想要自定义单个插件结束任务后执行自己的代码，不想执行默认代码请传入 True 。

**后续又添加了一个必要参数 TaskInfo 用于后续更方便获取任务名称**

您会Python，所以您可以在此插件模板中随意修改。

感谢您的阅读！！！



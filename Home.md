Welcome to the Windows-TaskSchedule wiki!
----------------------------------------
### 依赖项介绍
  .Net Framework 版本  >= 4.0,推荐使用 4.5.2 <br/>
  Topshelf  -----Windows服务 工具库 <br/>
  Quartz.net  ------Quartz任务调度库，只用到了Cron表达式（设定触发条件），以及ScheduleFactory任务工厂类 <br/>
  NLog  -----.net下的日志组件。 <br/>
  Dapper  -----.net下优秀的轻量级ORM开源库（未来版本引入,将作为web版本运行） <br/>
  NewtonSoft.Json  -----json序列化开源库（未来版本引入，将作为web版本运行） <br/>

### 安装/卸载
Windows.TaskSchedule\Tools文件夹下的install.bat
<br/>
**注意：该脚本出现中文乱码的现象,请想办法另存为ANSI编码（CMD不支持UTF-8）** 

### 配置
位于 Windows.TaskSchedule\Config文件夹下
* Jobs.config  ----计划任务
* NLog.config  ----NLog，日志工具的配置项

### 程序其他的自定义配置项（根目录下）
* Windows.TaskSchedule.exe.config  -----自动服务根config文件
* Windows.TaskSchedule.Extends.dll.config  -----Windows.TaskSchedule.Extends项目下的config文件

### 有没有栗子可以吃啊？
有的，请看Extend项目下的DemoJob类。
或者点击这里：[DemoJob.cs](https://github.com/xujun4610/Windows-TaskSchedule/blob/master/Windows.TaskSchedule.Extends/DemoJob.cs)
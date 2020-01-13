一、Sublime Text 安装
===
【官方下载】：http://www.sublimetext.com/3
---
【本地安装】： 
---
1. 管理员命令打开C:\Windows\System32\drivers\etc位置下的hosts文件<br>
1. 在hosts中添加	127.0.0.1   license.sublimehq.com<br>
1. 下载并选择安装包SublimeTextBuild3207x64Setup.exe进行安装<br>
1. 打开sublime安装文件地址，将破解文件复制到安装文件地址<br>
1. 以管理员身份运行破解文件，复制破解文件中的注册码<br>
1. 打来sublime help-enterlicense 输入注册码，重启sublime<br>

二、Package Control安装方法
===
2.1 方法一：
---
1. 通过快捷键ctrl+`（Esc和Tab中间的那个键）或者View > Show Console打开控制台

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/showConsole.png)

2. 复制如下代码粘贴回车

```Python
import urllib.request,os,hashlib; h = 'df21e130d211cfc94d9b0905775a7c0f' + '1e3d39e33b79698005270310898eea76'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/consoleCode.png)

2.2 方法二
---
1. 下载文件：https://github.com/wbond/sublime_package_control
2. 解压之后，更新文件夹名称为”Package Control”
3. 拷贝刚才的"Package Control"文件夹到Perferences > Browse Packages目录下

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/browsePackages.png)

4. 打开Preferences，看到Package Settings和Package Control选项即安装成功

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/packageControl.png)

三、Package Control安装问题
===
3.1 失败原因
---
1. 提示**There are no packages available for installation**弹窗，说明被GWF墙了
2. 绑定**host 50.116.34.243 sublime.wbond.net**，说明被GWF墙了
3. 通过Ctrl+`打开控制台可以看见如下报错，说明channel_v3.json文件获取不到

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/channelJsonError.png)

3.2 解决方法
---
1. 选择Preferences > Package Settings > Package Control > Settings – User,修改Package Control.sublime-settings文件

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/packageControlSettings.png)

2. 添加如下代码：
```Python
"channels":
    [
        "http://static.bolin.site/channel_v3.json",
    ],
```

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/packageControlUserSettings.png)

3. channel_v3.json可用下载列表<br>
http://static.bolin.site/channel_v3.json<br>
https://packagecontrol.io/channel_v3.json<br>
https://web.archive.org/web/20160103232808/https://packagecontrol.io/channel_v3.json<br>       https://gist.githubusercontent.com/nick1m/660ed046a096dae0b0ab/raw/e6e9e23a0bb48b44537f61025fbc359f8d586eb4/channel_v3.json<br>

四、安装SublimeREPL插件
===
1. 选择Tools > Command Palette...

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/commandPalette.png)

2. 输入install package

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/installPackage.png)

3. 等待弹窗出来之后，输入sublimerepl，选择sublimerepl安装（此处已安装所以截图中列表未显示sublimerepl选项）

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/installSublimeREPL.png)

4. 安装成功，显示如下图

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/sumblimeREPLPython.png)

5. 设置Python运行环境，路径Sublime Text 3\Packages\SublimeREPL\config\Python下修改Main.sublime-menu文件

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/mainSublimeMenu.png)

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/mainSublimeMenuModify.png)

6. 设置快捷键Preferences > Key Bindings

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/keyBindings.png)

7. 定义f5直接运行*.py文件，f8调试*.py文件

![](https://github.com/zywisdoml/wiki/blob/master/SublimeText/image/keymapUser.png)

```Python
[
    {
    "keys": ["f5"],
    "caption": "SublimeREPL: Python - RUN current file",
    "command": "run_existing_window_command",
    "args": {
        "id": "repl_python_run",
        "file": "config/Python/Main.sublime-menu"}
    },
    {
    "keys": ["f8"],
    "caption": "SublimeREPL: Python - PDB current file",
    "command": "run_existing_window_command",
    "args": {
        "id": "repl_python_pdb",
        "file": "config/Python/Main.sublime-menu"}
    },   
]
```
五、pdb常用命令
===
|命令|解释|
|------|------|
|break 或 b 设置断点|	设置断点|
|continue 或 c|	继续执行程序|
|list 或 l|	查看当前行的代码段|
|step 或 s|	进入函数|
|return 或 r|	执行代码直到从当前函数返回|
|exit 或 q|	中止并退出|
|next 或 n|	执行下一行|
|pp|	打印变量的值|
|help|	帮助|
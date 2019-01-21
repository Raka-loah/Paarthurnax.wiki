1. 安装Twisted，Windows下记得安装C++的编译环境和Windows SDK……

> pip install Twisted[windows_platform] 

2. 把以下内容保存成bat批处理：

> @echo off
>
> title Warframe qq bot api for CoolQ HTTP
>
> cd /d <你下载这个插件的文件夹>
>
> SET PYTHONPATH=. 
>
> twistd web --port tcp:8888 --wsgi app_twistd.app -n

3. 双击执行批处理即可。
首先自己装上 Python 3.6+  
https://www.python.org/downloads/

然后一把梭安装依赖库：
```
pip install -r requirements.txt --upgrade
```

修复 librosa 问题：  
> 下载并解压 ffmpeg： https://ffmpeg.zeranoe.com/builds/  
> 假设解压在 F 盘，ffmpeg 程序路径为 `F:\\ffmpeg.exe`  
> 找到 `Python` 安装目录下 `Lib\site-packages\audioread` 文件夹的 `ffdec.py` 文件。  
> 修改第 32 行，修改为你的 `ffmpeg` 程序路径，设置成这样：  
> `COMMANDS = ('F:\\ffmpeg.exe', 'avconv')`  
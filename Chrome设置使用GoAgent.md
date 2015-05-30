* 首先你的MAC系统已经安装了chrome，如果没有，请自行安装。
* 安装SwitchySharp扩展：方法[点这](https://github.com/fxzy88/GoAgent/wiki/Proxy-SwitchySharp)
* 选择代理模式：点一下chrome右上角的地球图标，下拉菜单有几种代理模式，点一下【自动切换模式】，建议在一般情况下使用这种模式，比较方便自定义。
* 下载和运行goagnt：链接: http://pan.baidu.com/s/1bnhNUA7 密码: khrw
* 解压goagnt：下载后解压出来，解压的时候选择【解压到当前的文件夹】这样的操作，因为压缩包内已经包含goag














nt这个文件夹，确保打开goagnt文件夹就能看见里面的十个文件，然后把goagnt文件夹拖拽到如下图位置，确认路径没有错误（下图左边的红箭头所指的地方写的名字是aa，这个在你那里可能是别的名字，只要认准是那个”小房子“的图标就行。


![github](https://lh6.googleusercontent.com/-SH_Q4kFnukg/VWk1BYb2sfI/AAAAAAAAAWY/2FrVcRCebno/w336-h346-no/68747470733a2f2f716e796365712e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d6a483751616e4142334836577554776a51556f3779356e74486462776c707956684e6d4833754972446f696334416a63395f39584a37535250677.png)


* 运行goagent：打开终端，输入cd goagnt回车，然后再输入python proxy.py回车，如下图：



这一步完成后就可以用之前设置好的chrome浏览器上外网了。以后每次使用只需要执行此步即可。


![github](https://lh3.googleusercontent.com/-W4CtImg0yPc/VWk1AxcOXbI/AAAAAAAAAWU/-zsx2LpZYkA/w523-h232-no/68747470733a2f2f716e796365712e626c333330312e6c69766566696c6573746f72652e636f6d2f79326d71314b705f784f5563354c66676a6b4949742d31784361444c52507a49705568356c5a5376373633316a483176414d48566d49574a2d776b30686.png)


## 注意：如果打开一些https链接出现<安全证书不受信任>的情况，只需要导入goagnt文件夹下的CA.crt证书就可以解决此问题。方法[点这](https://github.com/fxzy88/MAC-OS/wiki/%E5%AF%BC%E5%85%A5%E8%AF%81%E4%B9%A6)


## 这里的goagnt指的就是goagent！
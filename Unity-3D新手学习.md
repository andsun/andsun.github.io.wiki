* 0.Unity基础：[Link](http://www.jianshu.com/c/862ee8169b65) 
* 1. 加载进度条实现方案： [link](http://blog.csdn.net/qq18052887/article/details/50456480); [link](http://www.xuanyusong.com/archives/2764)
* 2. Unity 3D制作2D游戏的几种方法
    * 1.使用本身UGUI.
    * 2.把摄像机的投影改为正交投影,不考虑Z轴.
    * 3.使用Untiy自身的2D模式.
    * 4.使用2D TooKit插件.

* 3.混淆[link](http://www.xuanyusong.com/archives/2664);
* 4.工具比较:GoKit/LeanTween/ITween/HotTween/ToTween:[link](http://blog.csdn.net/kaitiren/article/details/46789367)
* 5.unity shader入门精要：链接：http://pan.baidu.com/s/1nv99CoT 密码：92zd
* 6.Unity3D核心 Component：[link](http://www.open-open.com/lib/view/open1455675945058.html);
* 7.Unity的脚本生命周期：[link](http://blog.csdn.net//likendsl/article/details/50248245);
* 8.Unity的GUILayout：[Link](http://blog.csdn.net/likendsl/article/details/50254827);
* 9.Unity学习路线：[link](http://www.jianshu.com/p/67766ac12f27)

* mac下实现unity的多开：[link](http://blog.csdn.net/a351945755/article/details/51706674);
* unity实现Android多分辨率适配[see](http://blog.csdn.net/a351945755/article/details/51735080);
* C#获取本地网络状态[see detail](http://www.cnblogs.com/taixihuase/p/5605113.html);
* Unity打印log到控制台或者屏幕[see detail](http://blog.csdn.net/cartzhang/article/details/49818953);
* Unity文件路径解析了解：[Detail](http://www.360doc.com/content/15/0701/16/12282510_481947601.shtm)
* Unity C# 解析json文件，有两个库：litjson和Newtonsoft.json： [detail](http://www.cnblogs.com/freshman0216/p/4161800.html) 和 [detal](http://www.cnblogs.com/DomoYao/p/Json.html) 和 [detail](http://www.jianshu.com/p/aa0c10aca5cc) 和[detail](?)
* Unity set android sdk,build faile[detail](http://stackoverflow.com/questions/42538433/not-finding-android-sdk-unity#)google search:unity Invalid command android mac
* Unity android ios sdk [detail](http://www.jianshu.com/p/fa133b61fdf8) [detail](http://www.xuanyusong.com/archives/676);
* Unity遍历所选文件夹中包含某后缀名的文件路径 [DETAIL](http://blog.csdn.net/liqiangeastsun/article/details/42124283);
* 集成facebook的sdk和firebase，一定要保证里面android相关sdk版本一致，删除重复的jar和aar；
* visualstudio tools for unity [display](https://msdn.microsoft.com/zh-cn/library/dn940020.aspx);
* unity preferences set[doc](https://docs.unity3d.com/Manual/Preferences.html)
* Ugui onclick[link](http://blog.csdn.net/baidu_28955655/article/details/51387446)
* Unity 四分图二分图[link](http://lib.csdn.net/article/unity3d/24536?knId=1267)
* Unity 协程 [link](http://lib.csdn.net/article/unity3d/56376?knId=1267)
* UGUI 美术字体[link](http://lib.csdn.net/article/unity3d/38449?knId=1269);
* Unity change scenes [look](http://www.cnblogs.com/zsb517/p/4113538.html)
* unity 富文本 [link](https://docs.unity3d.com/Manual/StyledText.html);
* unity 打字机效果 [link](https://github.com/synchrok/TypeText);
* 自定义MenuItem[link](http://blog.csdn.net/zw514159799/article/details/50775502);
* 拓展Inspector[link](http://blog.csdn.net/puppet_master/article/details/51012298) & [link](http://blog.csdn.net/baidu_16312167/article/details/52089745);


##代码片段
* (GameObject)Instantiate();   改成 Instantiate() as Game Object; 好处是-->强转的时候不会报错；
* if(Obj != null){},在unity4.0以后可以简写成if(obj){};
* Invoke & Coroutin[link](http://blog.csdn.net/a351945755/article/details/33738231})[link](http://blog.csdn.net/kitok/article/details/52180204);
* svn过滤文件：old：*.o *.lo *.la *.al .[0-9]* *.a *.pyc *.pyo *.rej *~ #*# .#* .*.swp .DS_Store  new: *.o,*.lo,*.la,*.al,.libs,*.so,*.so.[0-9]*,*.a,*.pyc,*.pyo,*.rej,*~,#*#,.#*,.*.swp,.DS_Store,.DS_Store?,*.svd,*.userprefs,*.csproj,*.pidb,*.suo,*.sln,*.user,*.unityproj,*.booproj,._*,.Spotlight-V100,.Trashes,ehthumbs.db,Thumbs.db,Library,Temp,obj,Temp/,Library/,ExportedObj/,obj/
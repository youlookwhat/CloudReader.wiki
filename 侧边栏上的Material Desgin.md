参考[Material Desgin中文文档][1]介绍，对于侧边栏也就是文档里的边框，有一套推荐的尺寸。值得注意的是Google只是推荐使用这套设计风格，意思是，如果你没有更好的UI设计，尽量按这套设计风格来做。我觉得网易云音乐是青出于蓝而胜于蓝，打破规则的前提是理解规则。

说了这么多废话，进入正题~

首先看官方推荐尺寸：
![边框](http://wiki.jikexueyuan.com/project/material-design/images/components-keylinesinlists-1_large_mdpi.png)

然后大家可以对照着查看网易云音乐的侧边栏布局，就会发现，基本遵循了，而且还优化一下，对于头像部分显示太高，反而感觉不太搭配。当然这只是我一名Android程序员的愚见，哈哈。

![元素](http://wiki.jikexueyuan.com/project/material-design/images/components-singlelinelists-8_large_mdpi.png)

当时布局的时候只是猜他的尺寸，后来想到去参考官方的设计规则来设计，使用了官方的尺寸后再看效果，发现基本和网易云音乐的侧边栏一致了。

网易云音乐的侧边栏效果：
![wangyi.png](http://upload-images.jianshu.io/upload_images/1354448-60effc104eac6ffb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

自己实现的侧边栏效果：
![Paste_Image.png](http://upload-images.jianshu.io/upload_images/1354448-60effc104eac6ffb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/840)

其中，头部的背景高度和背景透明度都有微调。才能达到舒适的效果(无耻的暴露了id(～￣▽￣)～)。


所以本部分只是唠嗑一下网易云音乐UI的细节处理处，O(∩_∩)O~

[1]:http://wiki.jikexueyuan.com/project/material-design/components/lists.html
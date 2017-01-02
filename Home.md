## CloudReader - 云阅
　　一款基于网易云音乐UI，使用GankIo及豆瓣api开发的符合Google Material Desgin阅读类的开源项目。项目采取的是Retrofit + RxJava + MVVM-DataBinding架构开发。

这里主要记录项目的细节优化。

### ToolBar 上的按钮点击效果
仔细研究的人知道，网易云音乐的UI是做的很精致的，就如一个``ToolBar``为例，上面的每个按钮的点击操作都有各自的效果。这给了用户一个很好的反馈，就是如下的效果。

![toolbar_click.gif](http://upload-images.jianshu.io/upload_images/1354448-71e53682c8ce9706.gif?imageMogr2/auto-orient/strip)

上图是在android 5.1系统下的效果图。在6.0上搜索的点击效果有些许改变，其他基本类似；5.0以下点击则都表现出一ba般选择器的效果。
然而做到以上的效果并不容易，需要你对``ToolBar``有深入的了解；不仅如此，水波纹的点击效果在不同的主题下是有不同的表现。


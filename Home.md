## CloudReader - 云阅
　　一款基于网易云音乐UI，使用GankIo及豆瓣api开发的符合Google Material Desgin阅读类的开源项目。项目采取的是Retrofit + RxJava + MVVM-DataBinding架构开发。

这里主要记录项目的细节优化。

### ToolBar 上的按钮点击效果
仔细研究的人知道，网易云音乐的UI做的很精致，就拿一个``ToolBar``为例，上面的每个按钮的点击操作都有各自的效果。这给了用户一个很好的反馈，就是如下的效果：

![toolbar_click.gif](http://upload-images.jianshu.io/upload_images/1354448-71e53682c8ce9706.gif?imageMogr2/auto-orient/strip)

上图是在android 5.1系统下的效果图。在6.0上搜索的点击效果有些许改变，其他基本类似；5.0以下点击则都表现出一般选择器的效果。

然而做到以上的效果并不容易，需要你对``ToolBar``有深入的了解；不仅如此，水波纹的点击效果在不同的主题下是有不同的表现。下面一起来谈谈如何达到以上的效果。

#### 关于ToolBar的布局
看到上图我们了解到一个``ToolBar``上有三种点击效果..

这就有点尴尬了..不急，我们慢慢来分析。利用SDK下的工具``uiautomatorviewer``可得知：左边的**菜单**按钮是``ToolBar``内部包裹的一个``Fragment``,其中是一个``ImageView``和一个小红点；然后中间是``HorizontalScrollView``，其中是三个``ImageView``；右边的搜索键则是通过设置``Menu``菜单而来，这样会有长按弹出“搜索”二字的提示。

现总结出两个问题：1、``ToolBar``上按钮的设置；2、不同按钮点击的水波纹效果

**对于1：** ``ToolBar``上按钮的设置

些许研究了``ToolBar``的使用后得知，可以直接在其内部包裹``Imageview``外，还可以通过菜单文件设置：

```java
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.main, menu);
        return true;
    }
```
其中，``main.xml``内容如下：

```java
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <item
        android:id="@+id/action_search"
        android:icon="@drawable/actionbar_search"// 显示图标
        android:orderInCategory="100"// 菜单显示优先级
        android:title="@string/actionbar_search"// Toast文字“搜索”
        app:showAsAction="always" />// 总是显示，其中还有"never"点击后弹出显示；``ifRoom``根据空间判断是否显示
</menu>
```
然后再找到菜单相应的``id``处理点击事件：

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.action_search:
//                Toast.makeText(this, "打开搜索页面", Toast.LENGTH_SHORT).show();
                return true;
            default:
                return super.onOptionsItemSelected(item);
        }
 }
```
这样就完成了两者点击效果不同的处理。

**对于2：**不同按钮点击的水波纹效果

这里不是使用``ripple``属性了，而是使用系统自带的点击水波纹选择器，给要产生点击效果的控件设置：

```java
android:background="?attr/selectableItemBackgroundBorderless"
```
然而设置后你会发现所有点击的颜色都是一致的，如果你使用主题：
```java
theme="@style/Theme.AppCompat.Light.NoActionBar"
```
点击效果就会全部是黑灰的，就是中间三个按钮的那种效果，如果想要点击效果是白色的话，需要设置主题：
```java
theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar"
```
知道这样后我们给不同的布局设置不同的主题就解决了这个问题。最终布局文件：

```java
<android.support.v7.widget.Toolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize"
            android:background="@color/colorTheme"
            app:contentInsetStart="0.0dp"
            app:popupTheme="@style/ThemeOverlay.AppCompat.Light"
            app:theme="@style/ThemeOverlay.AppCompat.Dark.ActionBar">

            <FrameLayout
                android:id="@+id/ll_title_menu"
                android:layout_width="wrap_content"
                android:layout_height="match_parent"
                android:background="?attr/selectableItemBackgroundBorderless"
                android:paddingLeft="15dp"
                android:paddingRight="15dp">

                <ImageView
                    android:id="@+id/iv_title_menu"
                    android:layout_width="23dp"
                    android:layout_height="wrap_content"
                    android:layout_gravity="center"
                    android:src="@drawable/titlebar_menu" />
            </FrameLayout>

            <HorizontalScrollView
                android:layout_width="wrap_content"
                android:layout_height="match_parent"
                android:layout_gravity="center">

                <LinearLayout
                    android:layout_width="wrap_content"
                    android:layout_height="match_parent"
                    android:background="?attr/selectableItemBackgroundBorderless"
                    app:theme="@style/Theme.AppCompat.Light.NoActionBar">

                    <ImageView
                        android:id="@+id/iv_title_gank"
                        android:layout_width="55dp"
                        android:layout_height="wrap_content"
                        android:layout_gravity="center"
                        android:background="?attr/selectableItemBackgroundBorderless"
                        android:src="@drawable/titlebar_disco" />

                    <ImageView
                        android:id="@+id/iv_title_one"
                        android:layout_width="55dp"
                        android:layout_height="match_parent"
                        android:background="?attr/selectableItemBackgroundBorderless"
                        android:src="@drawable/titlebar_music" />

                    <ImageView
                        android:id="@+id/iv_title_dou"
                        android:layout_width="55dp"
                        android:layout_height="match_parent"
                        android:background="?attr/selectableItemBackgroundBorderless"
                        android:src="@drawable/titlebar_friends" />

                </LinearLayout>

            </HorizontalScrollView>

 </android.support.v7.widget.Toolbar>
```

这样就得到了我们想要的效果~


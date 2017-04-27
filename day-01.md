## day 01
##  一、 什么是小程序？
不需要下载，就可以直接使用的应用。不是html5,即用即走，拥有离线能力，一次开发，多端兼容。用户扫一扫，或者搜一搜就可以即可打开应用。

## 二、阅读学习官方文档
[微信小程序官方文档](https://mp.weixin.qq.com/debug/wxadoc/dev/framework/config.html)

## 三、开发工具：1、微信开发者工具   2、Subime Text
用sublime开发小程序，并在sublime定义小程序代码片段,详见：[小程序代码片段](https://github.com/tc-h5/tc-weapp-snippets)。下载解压，放到Sublime –preferences—packages—user里面即可。使用：如输入wxapp---enter键。

## 四、小程序配置文件详解（全局配置文件app.json）
基本组成：

### 1、pages:设置文件路径，所有页面必须在此处注册，否则无法加载。 

### 2、window:设置窗体（状态栏，导航条，标题，背景）

**navigationBarBackgroundColor     导航栏背景色** 

**navigationBarTextStyle     导航栏标题颜色**

**navigationBarTitleText    导航栏标题文字内容**

（注意：如果写在页面json里，直接定义就可以，不用再在window里：{"navigationBarTitleText":"测试"}）

**backgroundColor   背景色**

**backgroundTextStyle    下拉背景字体，loading图的样式**

**enablePullDownRefresh     是否开启下拉刷新**

### 3、tabBar：设置底部tab

**color 颜色**

**selectedColor 选中tab的颜色**

**backgroundColor tab的背景色**

**borderStyle 边框颜色**

**list  tab列表**：pagePath 路径、text 文本、iconPath 图片路径、selectedIconPath 选中图片路径、position 位置（top、bottom）

### 4、networkTimeout 设置网络超时时间

### 5、debug 是否开启debug

## 五、生命周期（逻辑层）

### 1、小程序的生命周期

**onLaunch** 小程序初始化

**onShow** 小程序显示

**onHide** 小程序隐藏

**onError** 小程序出错

其他函数：如


**getUSerInfo** 获取用户信息

**globalData** 定义全局数据

......

### 2、页面的生命周期（页面js--page函数）

**data** 页面数据

**onLoad** 监听页面加载

**onReady**  页面加载成功

**onShow** 页面显示

**onHide** 页面隐藏

**onUnload**  页面卸载

**onPullDownRefresh**  监听页面下拉动作

**onReachBottom**  页面上拉触底

**onShareAppMessage**  用户点击右上角分享

......


## 六、API








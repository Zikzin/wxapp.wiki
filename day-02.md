## day 02
## 七、新增特性


1、rpx(规定屏幕宽为750rpx。1rpx = 1物理像素。1px = 2rpx。)

不同手机的物理像素值不太一样：

如：iphone 6 : 屏幕宽为375px，750rpx / 375px = 2物理像素,所以在这里 1像素 = 2物理像素。


iPhone 5：屏幕宽为320px, 750/320 约等1.17,所以在这里 1像素 = 1.17物理像素。


iPhone 6plus：屏幕宽为414px, 750/414 约等1.8,所以在这里 1像素 = 1.8物理像素。


2、样式引入（@import "path"这是相对路径）

3、选择器部分支持（.class , #id , element , ::before , ::after）

## 八、弹性盒（flex）


### 核心：掌握2组概念 ：


### 1、容器和项目的概念   


如：`<view class="container">  <!-- 容器 -->
    <view class="item">1</view> <!-- 项目 -->
    <view class="item">2</view> <!-- 项目 -->
    <view class="item">3</view> <!-- 项目 -->
</view> `

### 容器可用属性：

1、**display:flex;**

2、**flex-direction** 定义主轴的方向

3、**flex-wrap** 定义轴线的排列方式。值为：

**nowrap**： flex容器为单行。该情况下flex子项可能会溢出容器 。
**wrap**： flex容器为多行。该情况下flex子项溢出的部分会被放置到新行，子项内部会发生断行。
**wrap-reverse**： 反转 wrap 排列。 

4、**flex-flow**  flex-direction 和 flex-wrap 的缩写

5、**justify-content**  主轴的对齐方式，值为**flex-start**、**flex-end**、**center**、**space-between（两端对齐）**、**space-around（项目两侧的间隔相等）**

6、**align-items** 交叉轴的对齐方式，值为**flex-start**、**flex-end**、**center**、**baseline（项目第一行文字的基线对齐）**、**stretch（默认值）**

7、**align-content** 定义多根轴线的对齐方式，项目只有一根轴线的话，该属性不起作用，值为**flex-start**、**flex-end**、**center**、**space-between**、**space-around**、**stretch（默认值）**


#### 项目可用属性：

1、**order** 项目的排列顺序，值越小排在越前面


2、**flex-grow** 定义项目的放大比例，默认为0，如果存在剩余空间，也不放大。值为1，等比例放大；如果一个为2，其他为1，则平分按照比例剩余空间的。


3、**flex-shrink** 定义项目的缩小比例，默认为1。值为1，按照比例缩小；值为0，其他项目为1，则为0值的不缩小。


4、**flex-basics** 定义在分配多余空间之前，项目占据主轴空间，默认值为auto,即本来的大小。


5、**flex** 是flex-grow、flex-shrink、flex-basics的缩写，默认为0、1、auto。 auto（1、1、auto）; none（0、0、auto）。


### 2、主轴和交叉轴的概念。


这是相对而言的。若主轴为X轴，则其交叉轴即为y轴；若主轴为y轴，则其交叉轴为X轴。用flex-direction可以控制主轴方向。


## 八、语法结构

### 1、数据绑定

### 2、渲染（条件、循环）

a、条件渲染语法：wx:if="{{}}"、wx:elif="{{}}"、wx:else。


`<!-- 条件渲染 -->`
    `<!-- 第一种判断 -->`
`<view wx:if="{{conditon>90}}">100</view>`
`<view wx:elif="{{conditon>80}}">94</view>`
`<view wx:else>60</view>`

    `<!-- 第二种判断 -->`
`<view wx:if="{{conditon>90}}">100</view>`

    `<!-- 第三种判断 -->`
`<view wx:if="{{conditon>90}}">100</view>`
`<view wx:else>60</view>`


b、循环渲染语法：wx:for="{{}}"  每个值：{{item.**}}，wx:key


` <!-- 例子1：item是默认的项目-->
<view wx:for="{{list}}">
    {{index+1}}.{{item.name}}-->{{item.address}}
</view>
    <!-- 例子2：将item改成别的名称-->
<view wx:for="{{list}}" wx:for-item="a" wx:for-index="b">
    {{b}}.{{a.name}}-->{{a.address}}
</view>


<view wx:for="{{array}}" wx:key="*this">{{item}}</view>`


c、wx:if vs hidden

`<view data-flag="1" wx:if="{{flag}}">
    wx:if vs hidden的区别
</view>
<view data-flag="2" hidden="{{flag}}">
    wx:if vs hidden的区别
</view>`


若flag为true,则出现1，若为false,则1不出现，只会出现2。（不是很清楚用途）


d、block仅是一个包裹函数，不是小程序里提供的组件。


### 3、模板（template）


e、template。引用：1、import  2、include

import可以参与页面的解析，include只能引入静态的文件。


### 4、事件


### (1) 视图层到逻辑层的通讯方式。


### (2) 事件对象可以携带额外信息。


### (3) 分类：

a、冒泡事件。（touch***,tap,longtab）


b、非冒泡事件。


### (4) 事件绑定（bind***，catch***）

### a、 bind不阻止冒泡事件向上冒泡

### b、 catch阻止冒泡事件向上冒泡

### (7）事件对象（type、timeStamp、target、currenttarget）

###（8）type 代表事件类型

###（9）timeStamp 触发事件所经过的毫秒数

###（10）Target触发事件的源组件

###（11）currentTarget 事件绑定的当前对象

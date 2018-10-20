# WeChatTicket（微信抢票）交付文档
#### version 1.0
#### 编写者（按汉语拼音排序）：
#### 陈亦捷 Yijie Chen 2016013233
#### 冯昊 Hao Feng 2016013255
#### 李帅 Shuai Li 2016013270
#### 周展平 Zhanping Zhou 2016013253

<br>

## 一、交付产品
![](http://mmbiz.qpic.cn/mmbiz_jpg/niclBsp8wOVqRW53lqWxf0y7ujfEcNFXgUGv5yTmpHGZaYE2aX7Ia5JhWdavibnTxHpLXibVmrjz9ppRWv7bPJDZg/0)

后台页面地址:[http://ticket.wecode-onlinejudge.xyz/a](http://ticket.wecode-onlinejudge.xyz/a)

管理员账号:******

管理员密码:******

git地址: https://github.com/chenyijie2016/WeChatTicket.git
## 二、产品目标

通过一周的开发时间，在助教提供的前后端基本框架之上，完成一个微信抢票平台。

功能性需求：支持微信端绑定、查看活动及详情、抢票、取票、退票等服务；支持后台管理员创建、编辑、发布活动，调整活动列表，检票等功能。

性能需求：能够正确地进行事务处理；数据库安全、稳定；不泄露用户信息；支持平均每秒95左右的响应、少于3秒的平均响应时间、低于0.5%的平均错误率。

## 三、设计实现
### 1.后端接口
#### 基本方法

本项目已经封装了APIView类作为所有前后端接口的基类，并且在说明文档中详细介绍了后端GET和POST接口的实现方法。因此我们只需要从APIView中派生出子类，根据文档中的要求实现该子类的get和post方法即可。

此外，我们需要在各app中的*url.py*文件中将URL和我们实现的后端接口进行绑定，使得前端发送的请求能够得到正确的处理。但值得注意的是，与一般Django的路由分配方法不同的是，本项目中的web请求并不是发送给我们定义的视图函数，而是发送给了我们定义的APIView子类的``as_view()``方法，因此我们进行路由绑定时我们应该使用以下写法：

```python
url(r'^login/?$', AdminLogin.as_view())
```

其中``AdminLogin``是我们从APIView派生出来的子类。通过这种方法我们可以通过继承复用父类中的视图函数。

#### 技术细节

具体实现部分，本项目中使用了Django中的Models模块来与数据库进行交互，并定义了User、Activity和Ticket三个数据库模型，大部分后端接口只需要通过模型中提供的方法查询数据库获取符合条件的对象，例如

```python
activity = Activity.objects.get(id=input['id'])
```

然后根据要求修改该对象中的数据，并通过``activity.save()``方法保存到数据库中；或者直接向前端返回所请求的数据。

#### 实现难点

- ImageUpload

该接口的``self.input['image']``不是与其他接口类似的字符串，而是前端上传图片的**二进制文件**的**数组**，该数组只有一个元素，因此我们需要通过``img=self.input['image']``取出第一个元素，即上传图片的二进制文件，然后通过I/O操作将二进制文件写入到服务器的本地路径。需要注意的是，上传的文件只能保存到硬盘中，不能储存到数据库，否则会引发严重的数据库性能问题。

- ActivityMenu

在实现该接口的时候，一开始考虑的是将menuIndex作为Activity的一个字段储存到数据库中，然而在询问助教的时候得到了不需要对数据库进行操作的答复。在重新仔细翻阅了项目文档之后，我们在*wechat/views.py*文件中找到了封装在``CustomWeChatView``中的类方法``update_menu``，该方法中调用了一些与微信菜单交互的接口，可获取公众号中显示的菜单，并实现了设置微信菜单中的条目的功能。因此在``ActivityMenu``的``post``方法中直接调用了``CustomWeChatView.update_menu``方法对微信菜单进行设置；而在``get``方法中则参照了``update_menu``中的实现来获取当前菜单中的活动及其位置。

由于目前点击“抢啥”返回的是右侧抢票列表中对应的内容，因此需要对右侧抢票列表中活动对应ID进行缓存。在`wechat/models.py`中新建一个类`MenuIdList`用于缓存，在get时会检查如果没有缓存则先向微信服务器获取。



## 四、测试方案
### 1. 单元测试

我们采用Django内置的Client和Testcase库进行单元测试。我们创建自己的单元测试类，对应于一个或多个功能相近的后端API。在每个单元测试类中，对不同的场景进行测试，包括成功的情况以及条件分别不满足的情况等。

具体来说，首先，在单元测试类的 `setUp` 方法中为测试做好准备，一般来说主要是数据的准备。然后，对于每一个测试场景，通过 `Client` 类的实例模拟 `get` 和 `post` 请求，通过检查：

+  `response` 的http状态码
+  `response` 中的数据
+  后端数据库中的数据
+  后端发出的各种自定义的异常

来测试该单元的行为是否符合预期。

对于微信上的点击操作等内容，在取消掉对微信校验之后进行模拟XML的发送与接收、解析操作。通过对这些内容的验证来确定是否功能正常。

### 2. 功能测试

（1）模拟一个微信用户的行为：

+ 扫码，关注微信公众号
+ 点击 `抢啥` 、`查票` ，点击 `抢票` 中的活动，均被告知需要进行绑定
+ 点击绑定，进入页面，输入用户名、密码进行绑定
+ 点击 `抢啥` ，获得可抢票的活动的列表
+ 点击 `查票` ，还没有电子票
+ 输入“抢票 活动名”，如果抢票成功就会返回提示抢票成功的消息
+ 点击 `抢票` 中的活动，如果抢票成功就会返回提示抢票成功的消息
+ 输入“取票 活动名”，如果已经抢到了票就可以查看到电子票
+ 输入“退票 活动名”，如果已经抢到了票，并且退票成功，就会返回提示退票成功的消息
+ 多次进行抢票、退票操作，结果正确
+ 用户可以进行解绑，此时行为与未登录前一致

（2）模拟后台管理员的行为：

+ 输入正确的用户名、密码登录
+ 点击 `新增活动`，输入相应字段，点击 `发布`
+ 在活动列表中点击 `检票`，输入一个已经抢票的用户，显示出用户检票成功
+ 用户在微信端尝试退票，公众号回复“不存在未使用的票”
+ 在活动列表中点击 `检票`，输入一个没有抢票的用户，后台显示找不到该用户
+ 在活动列表中点击 `详情`，可在网页中查看活动详情
+ 在活动列表中点击 `设置微信抢票菜单`，可更改用户在微信公众号中获取到的活动列表
+ 管理员登出

## 3. 并发测试

### 测试抢票接口

服务端接收微信消息的路由为``/wechat``，消息格式为XML

配置服务端忽略微信消息校验，即任何客户端都可以发起连接

抢票逻辑是处理用户发来的文本信息，消息字段如下，进行压力测试时，我们也需要模拟以下消息体

```xml

<xml>
  <ToUserName>< ![CDATA[toUser] ]></ToUserName>  
  <FromUserName>< ![CDATA[fromUser] ]></FromUserName>
  <CreateTime>1348831860</CreateTime> 
  <MsgType>< ![CDATA[text] ]></MsgType>  
  <Content>< ![CDATA[this is a test] ]></Content>
  <MsgId>1234567890123456</MsgId>
</xml>

```

### 测试方法:


1. 利用脚本事先在``wechat_user``数据表里生成已经绑定好的测试用户，将其用户的``open_id``全部保存在csv文件里
2. 设置测试计划，Jmeter项目结构如下:

```
- 测试计划
  - CSV数据文件设置
  - 线程组
    - HTTP请求
      - HTTP信息头管理器
    - BeanShell PostProcessor
    - 查看结果树
    - 汇总报告
```
每一项的关键设置: 
- ``CSV数据文件设置``:读取用户``open_id``到变量中
- ``线程组``设置合适的并发线程数与Up-time,指定永远循环
- ``HTTP请求``的``消息体数据``直接按上述XML格式填写，用户``open_id``(fromUser)用之前的变量替换即可
- ``HTTP信息头管理器``:设置请求头``Content-type=text/xml``(不知道有没有必要)
- ``BeanShell PostProcessor``填写``prev.setDataEncoding("UTF-8");``，正确设置显示返回数据的编码



### 实验

#### 测试环境(服务器):

```
----------------------------------------------------------------------
CPU model            : Intel(R) Xeon(R) CPU E5-2650 v4 @ 2.20GHz
Number of cores      : 1
CPU frequency        : 2199.998 MHz
Total size of Disk   : 25.1 GB (9.7 GB Used)
Total amount of Mem  : 985 MB (622 MB Used)
Total amount of Swap : 1023 MB (354 MB Used)
System uptime        : 24 days, 3 hour 38 min
Load average         : 0.00, 0.01, 0.01
OS                   : Ubuntu 18.04.1 LTS
Arch                 : x86_64 (64 Bit)
Kernel               : 4.15.0-34-generic
----------------------------------------------------------------------
I/O speed(1st run)   : 538 MB/s
I/O speed(2nd run)   : 531 MB/s
I/O speed(3rd run)   : 517 MB/s
Average I/O speed    : 528.7 MB/s
----------------------------------------------------------------------
Node Name                       IPv4 address            Download Speed
CacheFly                        205.234.175.175         177MB/s       
Linode, Tokyo, JP               106.187.96.148          19.0MB/s      
Linode, Singapore, SG           139.162.23.4            6.99MB/s      
Linode, London, UK              176.58.107.39           13.3MB/s      
Linode, Frankfurt, DE           139.162.130.8           15.0MB/s      
Linode, Fremont, CA             50.116.14.9             29.8MB/s      
Softlayer, Dallas, TX           173.192.68.18           44.6MB/s      
Softlayer, Seattle, WA          67.228.112.250          73.1MB/s      
Softlayer, Frankfurt, DE        159.122.69.4            6.49MB/s      
Softlayer, Singapore, SG        119.81.28.170           11.3MB/s      
Softlayer, HongKong, CN         119.81.130.170          11.7MB/s      
----------------------------------------------------------------------
Node Name                       IPv6 address            Download Speed
Linode, Atlanta, GA             2600:3c02::4b           35.6MB/s      
Linode, Dallas, TX              2600:3c00::4b           44.4MB/s      
Linode, Newark, NJ              2600:3c03::4b           29.5MB/s      
Linode, Singapore, SG           2400:8901::4b           12.5MB/s      
Linode, Tokyo, JP               2400:8900::4b           20.6MB/s      
Softlayer, San Jose, CA         2607:f0d0:2601:2a::4    81.7MB/s      
Softlayer, Washington, WA       2607:f0d0:3001:78::2    22.4MB/s      
Softlayer, Paris, FR            2a03:8180:1301:8::4     12.5MB/s      
Softlayer, Singapore, SG        2401:c900:1101:8::2     11.0MB/s      
Softlayer, Tokyo, JP            2401:c900:1001:16::4    8.61MB/s      
----------------------------------------------------------------------
 ```

- 服务器带宽:1Gbps
- mysql:``mysql  Ver 14.14 Distrib 5.7.23, for Linux (x86_64) using  EditLine wrapper``
- python:``Python 3.6.6``
- django:1.9.5
- uwsgi中关于性能的部分设置:
```
worker = 2
max-requests = 2000   
limit-as = 512
buffer-size = 300000
```
#### 测试结果:
以300线程同时并发，三万个用户在一段时间内抢三万张票为用例

1. 未修改数据库结构
  - 平均响应时间:4600-4800ms (min:320ms,max:87050ms)
  - 错误率(返回502/504): 1.57%
  - 每秒处理的请求数:67.2 (开始时大约75-77，随着压力测试逐渐进行下降到约65， 最低时达到55)
2. 修改数据库结构后(删除``unique_id``的索引,删除外键)
  - 平均响应时间:2800ms (min:330ms,max:67528ms)
  - 错误率:0.34%
  - 每秒处理的请求数:94.7 (开始时大约100-102，随着压力测试逐渐进行下降到约95， 最低时达到90)

### 实验结论

从以上两个实验结果可以看出，面对对数据库写入请求为主要压力的抢票活动时，
对于数据表删除索引和剔除外键可以有效的提升并发性能。

## 五、系统部署

使用``nginx``+``uwsgi``+``django``的部署方式

- nginx处理静态文件，并转发api路由下的请求到uwsgi服务器
- uwsgi使用django后端处理api请求

为保证环境的一致性，python环境使用virtualenv控制，每一次部署前都会删除之前的环境并重新建立


## 六、过程管理
### 1. 迭代过程

开发时间：10.12-10.18

（1）第一轮迭代：10.12-10.15， 系统可以在服务器上运行，支持微信公众号内的基本交互，支持后台访问。微信公众号handlers基本完成，后台管理API全部完成并通过单元测试。

（2）第二轮迭代：10.16-10.17，完成所有的微信公众号handlers，系统开发工作基本完成

（3）第三轮迭代：10.18，进行功能测试，利用`JMeter`进行并发测试，进行bug fix，撰写交付文档

### 2. 任务分工
陈亦捷：后端服务器部署、Travis持续集成配置、`JMeter`并发测试\
冯昊：微信公众平台配置、微信接口API（userpage）、微信handlers及单元测试\
李帅：微信接口API 9-12（adminpage）及单元测试、数据库锁\
周展平：微信接口API 4-8（adminpage）及单元测试、去除外键及索引

### 3. 持续集成，持续交付与持续部署

采用``travisCI``与``jenkins``并行的模式

- 版本管理中的持续集成:使用travisCI进行单元测试，并检查可能存在的代码错误
- 测试环境中的持续交付与部署:使用jenkins进行持续交付过程，方便线上测试并发现部署过程中的问题，同时对于该项目，持续交付过程与持续部署过程的所需要的脚本基本一致，稍微改动即可以实现自动部署

1. travisCI持续集成与测试

这一部分较为简单，直接按照travisCI官网教程操作即可，最后跑一下单元测试即可

2. jenkins自动测试与交付

jenkins分为两个构建任务:

- 第一个执行测试任务，每两分钟轮询git仓库的master分支抓取最新更改，重新建立虚拟环境进行单元测试，实际上就是校验一遍travisCI的测试结果，避免产生错误。
- 第二个执行部署任务，触发器设置为当上一个构建任务构建稳定(项目单元测试通过)时执行:通过脚步，清除原有的项目部署环境并重建，重启相关服务进程
    

***
**这样，每一次提交的代码都会进行测试，并且在通过了基本的单元测试流程后会被自动的交付到线上测试环境中，方便微信端与网页端的实际交互测试。并且，由于交付测试脚本的自动化性，之后进行实际部署时也只需要稍微修改便可以达到持续部署的效果**
    

## 七、技术博客地址

陈亦捷：

- [bug解决及uwsgi部署Django项目](https://chen-yijie.blogspot.com/2018/10/uwsgi-django.html)
- [持续集成与自动部署配置-Django项目](https://chen-yijie.blogspot.com/2018/10/django.html)
- [Jmeter与压力测试](https://chen-yijie.blogspot.com/2018/10/jmeter.html)
- [持续集成实验总结](https://chen-yijie.blogspot.com/2018/10/summary.html)

(请自备梯子,墙内同步在:[https://www.jianshu.com/u/5ed7c3a27f29](https://www.jianshu.com/u/5ed7c3a27f29)[无markdown支持])


冯昊：

- [代码测试](https://www.jianshu.com/nb/30319209)
- [微信公众号第三方配置及接口](https://www.jianshu.com/p/0cdc3f85afa3)
- [MVC设计模式](https://www.jianshu.com/p/d90a5942e187)
- [持续集成实验总结](https://www.jianshu.com/p/098e83b351ad)

李帅：

- [Django 单元测试](https://www.jianshu.com/p/538ff60285a6)
- [悲观锁与乐观锁](https://www.jianshu.com/p/7607d7b6926a)
- [持续集成实验总结](https://www.jianshu.com/p/7607d7b6926a)


周展平：

- [Django 并发一致性](https://www.jianshu.com/p/a163a4cae53d)
- [Django 单元测试](https://www.jianshu.com/p/b7f9d034c5db)
- [持续集成实验总结](https://www.jianshu.com/p/e4dd93c9a4a7)
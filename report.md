## WeChatTicket（微信抢票）交付文档
#### version 1.0
#### 编写者（按汉语拼音排序）：
#### 陈亦捷 Yijie Chen 2016013233
#### 冯昊 Hao Feng 2016013255
#### 李帅 Shuai Li 2016013270
#### 周展平 Zhanping Zhou 2016013253

<br>

#### 一、交付产品
![](http://mmbiz.qpic.cn/mmbiz_jpg/niclBsp8wOVqRW53lqWxf0y7ujfEcNFXgUGv5yTmpHGZaYE2aX7Ia5JhWdavibnTxHpLXibVmrjz9ppRWv7bPJDZg/0)

#### 二、产品目标

通过一周的开发时间，在助教提供的前后端基本框架之上，完成一个微信抢票平台，至少支持基本的后端管理和核心抢票业务。



#### 三、设计实现



#### 四、测试方案



#### 五、系统部署



#### 六、过程管理
##### 1. 迭代过程

开发时间：10.12-10.19

（1）第一轮迭代：10.12-10.15， 系统可以在服务器上运行，支持微信公众号内的基本交互，支持后台访问。微信公众号handlers基本完成，后台管理API全部完成并通过单元测试。

（2）第二轮迭代：10.16-10.17，完成所有的微信公众号handlers，系统开发工作基本完成

（3）第三轮迭代：10.18- ，进行功能测试，利用`JMeter`进行并发测试，进行bug fix，撰写交付文档

##### 2. 任务分工
陈亦捷：后端服务器部署、Travis持续集成配置、`JMeter`并发测试\
冯昊：微信公众平台配置、微信接口API（userpage）及单元测试、其他需要完成的微信handlers\
李帅：微信接口API 9-12（adminpage）及单元测试\
周展平：微信接口API 4-8（adminpage）及单元测试

##### 3. 持续集成

#### 七、技术博客地址

陈亦捷：



冯昊：



李帅：



周展平：

[Django 并发一致性](https://www.jianshu.com/p/a163a4cae53d)

[Django 单元测试](https://www.jianshu.com/p/b7f9d034c5db)
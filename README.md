# 微信商家转账管理系统

https://mp.weixin.qq.com/s/EPUiXceiqZ6spVokugjT9g

![Image text](https://pic1.zhimg.com/70/v2-8c4c1bc2035e7688ca23ec26af568966_1440w.avis?source=172ae18b&biz_tag=Post)

#### 介绍
商家转账支持微信商户向用户微信零钱转账，为商户提供免费、安全的转账服务，资金实时到账。可用于现金营销、企业赔付、佣金报酬、采购货款、二手回收、公益补助、行政补贴、保险理赔等场景。

安全增强：微信提供免费安全医生服务、系统漏洞诊断，通过严格的安全策略实现24小时资金保护。
成本优化：用户主动选择入账，避免用户对账不清引发客诉，异常账户可在微信内闭环处理，降低客服介入率。

![Image text](https://picx.zhimg.com/v2-7490ed39bf86693c9e2a7f4b2ab8a3f5_1440w.jpg)

如果有多个商户号需要操作的话将会是一个不小的麻烦，因此实现一个工具来解决这种问题还是很有必要的。把多个商户号汇集到一处管理，想操作哪个商户号就选哪个商户号即可。

现在来看看这个工具具体都有哪些功能。

#### 1、商户信息管理

这里录入的是商户号相关信息，可以管理多个商户号。

![Image text](https://pic4.zhimg.com/v2-317a74860b03a88d999fa308d565c93d_1440w.jpg)

点击新增按钮。

![Image text](https://picx.zhimg.com/v2-4bf8c7c560d15ab69cdae80faba3f04d_1440w.jpg)

这些参数信息到微信支付商户平台获取。

![Image text](https://pic2.zhimg.com/v2-27e9ee1cbd32e54f4b6c0b73ef4b205d_1440w.jpg)

#### 2、公众号信息管理

这里录入的是公众号相关信息，可以管理多个公众号，录好公众号信息，在填写商户号信息的时候就可以直接选择绑定公众号，复用信息，不用每次都写一遍。

![Image text](https://pic2.zhimg.com/v2-ac4e7a50846bb8c6899e5444293d2937_1440w.jpg)

添加公众号信息。

![Image text](https://pic3.zhimg.com/v2-8a0bd3f99b87fe7fcb5adca3e7fdec08_1440w.jpg)

这些参数信息到微信公众号平台获取。

![Image text](https://pica.zhimg.com/v2-00c174551eef2ad5cace04442ee9500e_1440w.jpg)

#### 3、用户信息管理

这里是管理用户相关信息，当公众号设置都正确无误后，用户关注公众号或者发送openId关键词会自动同步信息。也可以手动单个新增或者批量导入。

![Image text](https://pic3.zhimg.com/v2-b04f20dc2fe54b22a8a19c0ab3ddadec_1440w.jpg)

新增用户信息。

![Image text](https://pic1.zhimg.com/v2-038957c88641342efcc6e69ef33b53b6_1440w.jpg)

导入用户信息。

![Image text](https://pic1.zhimg.com/v2-b3180a5caf9a5fac84a97f9355cf9e6a_1440w.jpg)

可以通过复制openId单笔转账或者导出openId批量转账。

![Image text](https://picx.zhimg.com/v2-dc51877b0360480d773aa661f4e72473_1440w.jpg)

#### 4、转账场景信息管理

这里是转账场景报备相关信息，预先根据需要填写，就可以在发起转账时直接选择，以便复用，不用每次转账都填写一遍。

![Image text](https://pic2.zhimg.com/v2-9f515cc9321013dbdfabf0a4a878afcd_1440w.jpg)

新增报备信息。

![Image text](https://pic1.zhimg.com/v2-627552b889c8342c67f33f7158581fea_1440w.jpg)

#### 5、转账管理

这里是转账管理，单笔转账和批量转账。

![Image text](https://pic1.zhimg.com/v2-42d60b6acc691d568e39be50ecc8f058_1440w.jpg)

##### 单笔转账

选择商户信息、转账场景、输入转账金额、转账备注、选择收款用户openId。

![Image text](https://pic4.zhimg.com/v2-90efeec54d4701a0eccf8296da6e3847_1440w.jpg)

##### 批量转账

选择商户信息、转账场景、上传批次名单。

![Image text](https://pica.zhimg.com/v2-7f8d152a0a9987fe5bc38524e132ef90_1440w.jpg)

批次名单需要下载模板或者直接从用户信息管理导出openId，按照模板要求填写转账信息，信息包括收款用户openId、收款方真实姓名、收款方qq邮箱地址、转账金额、转账备注。

![Image text](https://pic4.zhimg.com/v2-7c2f779a9a5252bf0d5ce984c749d563_1440w.jpg)

发起转账后，当状态为“待收款用户确认”，微信用户qq邮箱会收到一条“收益确认”的邮件通知，点击确认入口。

![Image text](https://pica.zhimg.com/v2-0cf093b5696f162c70f3a00994db858e_1440w.jpg)

打开确认页面，点击确认收款。

![Image text](https://picx.zhimg.com/v2-7490ed39bf86693c9e2a7f4b2ab8a3f5_1440w.jpg)

##### 撤销转账

在用户确认收款之前可以撤销付款。

![Image text](https://picx.zhimg.com/v2-d28fd26376867e3343c81460c29add8f_1440w.jpg)

##### 查看详情

![Image text](https://pic4.zhimg.com/v2-634b6bd6d09d8b9d7c2810525cbeac2d_1440w.jpg)

##### 申请电子回单

![Image text](https://pica.zhimg.com/v2-68670ee27891bf85a0b6484cddb2dad8_1440w.jpg)

##### 下载电子回单

![Image text](https://picx.zhimg.com/v2-8f26b227f0fc441a1ec02040af86c2e1_1440w.jpg)

商家转账电子回单。

![Image text](https://pica.zhimg.com/v2-b4aee10df8969cfbacb869ca192c2842_1440w.jpg)

#### 6、配置管理

这里是配置管理，设置系统发送邮箱和发送邮箱授权码。

![Image text](https://pic4.zhimg.com/v2-9c0a1c2f010f91d6062c5a1df92c50af_1440w.jpg)

微信支付商户平台可以设置转账额度、安全IP地址来保障商户资金安全，为操作保驾护航。

![Image text](https://pic4.zhimg.com/v2-535317c9eb1913e81dc88581f3c4ef93_1440w.jpg)

![Image text](https://pic1.zhimg.com/80/v2-fc64ca6384d51bffb28eb6e100c1185c_720w.png)

山水有相逢，来日皆可期，谢谢阅读，我们再会

我手中的金箍棒，上能通天，下能探海

Welcome to the JJToken wiki!

## 欢迎

JJToken是专门为企业，工会，商户端设计的通用Token，包含了不局限于发行，增发，销毁，转账等功能，在JJToken的基础上，我们特别为工会的每一种消费券单独发行了一种Token，通过JJToken和消费券的互相兑换，消费券之间的互相转账，让token在整个体系内流通，方便结算和管理。整个项目基于了[Truffle](https://www.trufflesuite.com/)和[OpenZepplin](https://openzeppelin.com/)进行，虽然整个项目看起来有点怪，但是几乎所有的开发内容都集成在./contracts/token/erc20中。


## 快速开始：
JJToken部署在 http://47.75.214.198:8502 上，您可以通过[metamask](https://metamask.io/)接入使用


## 账户准备
您可以建立一些账户，分别表示管理员，商城，企业，和员工，我们在以下的内容中会谈到这些角色的作用。


## 函数详解JJToken.sol

在整个./contract/token/erc20/JJToken.sol中

### 获取用户余额

getBalance()

### 增发JJToken

mint()

### 销毁JJToken

burn()

### 授权JJToken
 
approveTo()
在企业拿到JJToken后，企业会授权一部分JJToken给合约，让合约发行相应的预充值券给员工 //编者注

### 转账JJToken

transfer()

## 函数详解Coupon.sol

### 获取该Coupon的信息

getInfo()

### 获取地址上Coupon的余额

getBalance()

### 商户提现Coupon

withdraw()
商户体现本质上进行了两步操作： 1 销毁商户名下的Coupon， 2 从托管账户转账相应的JJToken给商户（按照一定比例，预置为90%）

### 企业批量购买Coupon

batchMint()
企业购买Coupon本质上进行了两步操作：1 转账相应的JJToken给平台托管账户， 2 对所有员工的账户的进行了Coupon的分发 //编者注

### 企业单独购买Coupon
企业购买Coupon本质上进行了两步操作：1 转账相应的JJToken给平台托管账户， 2 对所有员工的账户的进行了Coupon的分发 //编者注

### 企业购买JJToken

issue()

### 商家在提现的时候销毁对应的Coupon

burn()

### 员工在购买商品时向商家发起转账

transfer()

### 商家发起一笔退款

refund()


### 权限控制

在./contracts/access/Roles.sol中，我们对角色进行了分类，其中：

#### 增加一个商店
appendStore()  //只有管理员能操作

#### 增加一个企业
appendEnterprise() //只有管理员能操作

#### 获取商店数量
storesCount()  

#### 获取企业数量
enterprisesCount()  

#### 获取某个商店
veryStore() 

#### 获取某个企业
veryStore()

#### 更新一个商店
updateStore()

#### 更新一个企业
updateEnterprise()

#### 删除一个商店
deleteStore()

#### 删除一个企业
deleteEnterprise()








_以下功能暂时被废弃_  

在./contracts/access/AccessController.sol中，我们对角色进行了分类，其中：

#### 管理员
是平台的管理员，可以指定商家和企业
#### 商家
有权限发起提现
#### 企业
有权限发起购买Coupon




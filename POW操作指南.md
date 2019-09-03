## 1. 根据您的操作系统，下载相应版本的可执行程序

```
可执行程序下载地址：https://github.com/bigbangcore/BigBang/releases/tag/v0.2.0
```

## 2. 运行可执行程序
使用命令./bigbang makekeypair生成公私钥对，使用命令“.bigbang getpubkeyaddress $pubkey”获得钱包地址，备用
* 注：windows操作系统中，在当前目录下执行程序，“./bigbang”命令换成“bigbang”，下同

```
./bigbang makekeypair
{
    "privkey" : "514025fb4b6d6bdb15d4521d047d20ace5311fa10e2e8889adbd262f93dc673b",
    "pubkey" : "14d39e3a7e7c408eceb8dbb213cfe047bed25aa1e8e317e08c65f3f577f73e2f"
}

./bigbang getpubkeyaddress 14d39e3a7e7c408eceb8dbb213cfe047bed25aa1e8e317e08c65f3f577f73e2f
 15wzfexznydjrsr0qwfma2ppjqs3y1krkpbdvhkme81y7wemytcaf8k28--------公钥地址
```

## 3. 手动创建配置文件
* 启动程序后，会在系统根目录下生成.bigbang文件夹，在.bigbang文件夹下新建bigbang.conf文件，添加如下配置项：
（* 注：windows操作系统中.bigbang目录在当前可执行程序所在目录的上级目录的honme文件夹中）

```
#公钥地址
cryptonightaddress=15wzfexznydjrsr0qwfma2ppjqs3y1krkpbdvhkme81y7wemytcaf8k28
#私钥
cryptonightkey=514025fb4b6d6bdb15d4521d047d20ace5311fa10e2e8889adbd262f93dc673b
listen4 
#设置种子节点IP地址
dnseed=18.138.93.175 
#gateway默认不提供，则只能同步数据而不能对外提供服务
#gateway=127.0.0.1 
#设置使用测试网络
testnet
#可以直接连接以下主节点，或者注释掉它们使用dnseed自动适配
#addnode=18.139.37.48  #新加坡服务器节点
#addnode=18.182.192.156  #东京服务器节点
#addnode=18.138.93.175  #新加坡服务器节点
```

* ### 参数说明：
```
cryptonightaddress和cryptonightkey：为POW挖矿的相关参数，该参数不填写，则不参与POW挖矿，如果填写了该参数，则参与POW挖矿（选填）
listen4：监控IPV4地址
dnseed：dnseed服务器地址，本次测试的dnseed服务器IP为18.138.93.175（必填）
gateway：指本节点对外提供服务的地址。如果节点服务器在公网上，则填写本机IP地址，如果是在内网，则需要填写节点对应的公网IP地址，并且
需要在路由器上将地址映射到本机的9903端口上
testnet：为测试网络参数，表示接入的是测试网络
```

### 4. 完成配置后，重新启动程序，数据开始自动同步，可以通过下边命令获得区块高度

```
./bigbang getblockcount
- 3209
```

### 5. 将私钥导入钱包，这样操作后才能使用钱包

```
./bigbang importprivkey 514025fb4b6d6bdb15d4521d047d20ace5311fa10e2e8889adbd262f93dc673b 123456
-14d39e3a7e7c408eceb8dbb213cfe047bed25aa1e8e317e08c65f3f577f73e2f--------公钥

./bigbang listkey
[
    {
        "key" : "14d39e3a7e7c408eceb8dbb213cfe047bed25aa1e8e317e08c65f3f577f73e2f",
        "version" : 1,
        "locked" : true
    }
]
```

### 6. POW挖矿

```
./bigbang addnewtemplate mint '{"mint": "14d39e3a7e7c408eceb8dbb213cfe047bed25aa1e8e317e08c65f3f577f73e2f", "spent": "15wzfexznydjrsr0qwfma2ppjqs3y1krkpbdvhkme81y7wemytcaf8k28"}'
-20g01fmn3mwtg3vpfgvyg7bd0caa0aq2grsftr26mam18cmeftkxsesa8----挖矿模板地址

```

### 7. 查询Token奖励（通过挖矿模板地址，奖励都直接发放到挖矿模板地址上）

```

./bigbang getbalance -a=20g01fmn3mwtg3vpfgvyg7bd0caa0aq2grsftr26mam18cmeftkxsesa8

```

### 8. 转账操作（花费，需要解锁钱包）

```
* ./bigbang unlockkey $pubkey $pwd

eg：
./bigbang unlockkey bd63f3bf38e75f3b11fee4533514fac853caa0e00bb481e703ad1d1e92eae95b 123456
Unlock key successfully: bd63f3bf38e75f3b11fee4533514fac853caa0e00bb481e703ad1d1e92eae95b

./bigbang sendfrom $from $to $amount $fee
eg:
./bigbang sendfrom 20g01fmn3mwtg3vpfgvyg7bd0caa0aq2grsftr26mam18cmeftkxsesa8 20c03ddhd7j5345n1w31cq7aqes79hxw300jzye1pd741q48jh4rmtjfx 100 5

```
## 1. 根据[POW操作指南](https://github.com/bigbangcore/BigBang/wiki/POW%E6%93%8D%E4%BD%9C%E6%8C%87%E5%8D%97)完成关于POW挖矿的所有设置
说明：  
 1） 由于DPOS出块需要在区块高度到达一定程度之后才开始，在这之前是由POW出块，所以POW出块是DPOS出块的前序  
 2） 可执行程序下载地址：https://github.com/bigbangcore/BigBang/releases/tag/v0.2.0  
 3） windows操作系统中，在当前目录下执行程序，“./bigbang”命令换成“bigbang”，下同  

## 2. 运行可执行程序，使用命令./bigbang makekeypair再额外生成两组密钥备用  
说明：  
 1） 用于DPOS出块模板创建和相应钱包的使用  
 2） 使用命令./bigbang makekeypair生成两组公私钥对，使用命令“.bigbang getpubkeyaddress $pubkey”，通过公钥获得相应的公钥地址
```
密钥组一（花钱的）：
{
    "privkey" : "e7382046309d5a623bd87a75b666b088f53b8f86fa87a27d1aaafb5b174ca9f1",
    "pubkey" : "8e0594f219d5ffa30cc938fa9c26c76e0bfa3655fe91b67ee1b1891bee5dbb7f",
    "pubkeyaddress" : "1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4"
}

密钥组二（赚钱的）：
{
    "privkey" : "57bdb88a874facd3c1e5dada6b6ce4d7d271a101236523b9f0fd314576c96b4d",
    "pubkey" : "928aa9ac6e67b094024ca2a59a228eb6fd45a26bc3ee02d53b7689903f6a7941",
    "pubkeyaddress" : "185wpmfwgh5v3qn82xv1pq8j5zpv8w8mtmph4r0mmp1kpxb59ha99drea"
}

```

## 3. 手动修改POW中使用到得那个配置文件
* 在前面的[POW操作指南](https://github.com/bigbangcore/BigBang/wiki/POW操作指南)中有过对配置文件bigbang.conf的描述，我们将其修改如下：

```
# 设置使用测试网络
testnet
# 启动P2P监听（IPV4）
listen4   
# 启动统计功能  
statdata
# 填写DNSEED地址，如果没有DNSEED，需要填写addnode参数  
dnseed=18.138.93.175
# gateway默认不提供，则只能同步数据而不能对外提供服务
# gateway=
# 添加P2P节点地址，如果采用DNSEED方式，可以不用填写该参数
# addnode=
# POW挖矿参数：奖励花费地址（花钱的--公钥地址）
cryptonightaddress=15wzfexznydjrsr0qwfma2ppjqs3y1krkpbdvhkme81y7wemytcaf8k28
# POW挖矿参数：POW挖矿打包签名的私钥（赚钱的--私钥）
cryptonightkey=2f0d0cad44197616195558935407f9febc6028938022ce4dfc912e759c7b45f0
# DPOS挖矿参数：奖励花费地址
mpvssaddress=1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4
# DPOS挖矿参数：DPOS挖矿打包签名的私钥（即投票地址的私钥）
mpvsskey=185wpmfwgh5v3qn82xv1pq8j5zpv8w8mtmph4r0mmp1kpxb59ha99drea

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
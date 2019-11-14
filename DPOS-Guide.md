Complete all settings for POW mining with the help of [POW operation guide](https://github.com/bigbangcore/BigBang/wiki/POW-Guide)
--------------------------------------------------------------------------------------------------------------

**NOTE:**  
- Since the DPOS generate block needs to start after the block height reaches a certain level, and before that, the POW generate block is required before the DPOS
- Download address of executable program (please select the latest version):  

```  
https://github.com/bigbangcore/BigBang/releases  
```

- In the windows operating system,when executing the program in your current directory, please change the ". /bigbang" command to "bigbang". Same below. 

Run the executable program to generate two groups of standby keys  
--------------------------------------------------------------------------------------------------------------

**NOTE:**  
- Use to create DPOS template and Wallet  
- Use the command **"./bigbang makekeypair"** to generate two groups of public-private key pairs, and use the command **"./bigbang getpubkeyaddress $pubkey"** to obtain the public key address  

```
First key pairs (for spending):
{
    "privkey" : "e7382046309d5a623bd87a75b666b088f53b8f86fa87a27d1aaafb5b174ca9f1",
    "pubkey" : "8e0594f219d5ffa30cc938fa9c26c76e0bfa3655fe91b67ee1b1891bee5dbb7f",
    "pubkeyaddress" : "1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4"
}

Second key pairs (for mining):
{
    "privkey" : "57bdb88a874facd3c1e5dada6b6ce4d7d271a101236523b9f0fd314576c96b4d",
    "pubkey" : "928aa9ac6e67b094024ca2a59a228eb6fd45a26bc3ee02d53b7689903f6a7941"
}

```

Modify the configuration file used in POW
--------------------------------------------------------------------------------------------------------------
In the previous [POW Guide](https://github.com/bigbangcore/bigbang/wiki/pow-guide),we have described the configuration file **"bigbang.conf"**, which we will modify it as follows:

```
# use test net,do not set this parameter in real environment
#testnet
# Start P2P listening (IPv4)
listen4   

# Start statistics
statdata
# Fill in the dnseed address.If there is no dnseed,you need to fill in the addnode parameter 
dnseed=18.138.93.175

# By default, the IP address of the gateway can not be provided. At this time, only data can be synchronized, and external services cannot be provided
# gateway=
# The configuration of the primary node, but we don't need to set it when we don't know the primary node. Through dnseed, the primary node will be found automatically
# addnode=

# Public key address for POW(spending address)
cryptonightaddress=15wzfexznydjrsr0qwfma2ppjqs3y1krkpbdvhkme81y7wemytcaf8k28
# Private key for POW(Private key for signing)
cryptonightkey=2f0d0cad44197616195558935407f9febc6028938022ce4dfc912e759c7b45f0

# Public key address for DPOS(spending address)
mpvssaddress=1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4
# Private key for DPOS(Private key for signing)
mpvsskey=57bdb88a874facd3c1e5dada6b6ce4d7d271a101236523b9f0fd314576c96b4d

```

**NOTE:**  
If multiple DPOS nodes are configured on the same host,the port and rpcport parameters of each node should be different.

After the configuration is completed, restart the program, and the data starts to be synchronized automatically
--------------------------------------------------------------------------------------------------------------
Import DPOS mining template into Wallet
--------------------------------------------------------------------------------------------------------------

```
./bigbang addnewtemplate delegate '{"delegate": "928aa9ac6e67b094024ca2a59a228eb6fd45a26bc3ee02d53b7689903f6a7941", "owner": "1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4"}'
20m0bk8tjwt73gtjb4jv8r6sa04fe22r3ns2era8zbnn20qfv8sz38vg6 //template address

```

Vote
--------------------------------------------------------------------------------------------------------------
**NOTE:**  
When users transfer token to dpos mining template address,they will vote.The source address {$from} transferred in must be the corresponding value of owner parameter in dpos mining template address.  

```
Command: ./bigbang sendfrom <$Owner> <$Template Address>  <$Tokens>  
eg: ./bigbang sendfrom 1fyxnvvgvh6ry2znpj7z5adqt1dqce9mwz8wcj353zzahkwmm0p74y0t4 20m0bk8tjwt73gtjb4jv8r6sa04fe22r3ns2era8zbnn20qfv8sz38vg6 1000
```

**NOTE:** 
```
1) 节点需要配置DPOS挖矿参数，即mpvssaddress和mpvsskey，为了安全起见，这两参数应对应不同的私钥  
2) 需要向DPOS挖矿参数对应的DPOS模板地址转入TOKEN，TOKEN转出方必须是mpvssaddress参数的值，接收方为DPOS挖矿模板地址  
3) 转入的TOKEN数量，决定出块的权重，与总TOKEN数量的比值为权重，如果权重越大，则出DPOS块的机率就越大，如果权重较小，则出DPOS块的机率较小  
4) 总TOKEN数量为链总共发行的TOKEN数，随块高增涨而增加，可根据TOKEN发布规则计算出某块高的总TOKEN数量  
5) 第一阶段为POW出块，经过一定高度（公测过程中时长为7天，即过了7天（10080高度），实际正式上线后时常为3个月）之后，就可以出DPOS块（根据权重决定是否出DPOS块）  
```

Q&A  
--------------------------------------------------------------------------------------------------------------
```
1) POW出块到多少高度，DPOS可以开始出块？这是基于什么原理设置的？    
答：主链初始阶段，按POW方式出块，过了POW阶段，如果有投票，则有可能会出块DPOS，而是否出DPOS块，由POW和投票的权重及随机数来决定是POW出块还是DPOS出块。而第一阶段由POW出块是在程序中硬编码POW出块高度，低于该高度的，都由POW出块，当过了该高度，由根据投票及随机数来决定POW或DPOS出块。

2) DPOS节点需要获得多少票才能获得出块权？   
答：DPOS节点最低需要获得总TOKEN数的2%的TOKEN投票，才有机会参与DPOS节点竞争，而最后根据投票量选择排名前23位的节点参与随机数选择。需要获得多少票才能获得出块权，需要根据全网投票而定，节点投票越多，则获得出块权的机会越多。

3) DPOS出块权限与权重的关系是怎样的？  
答：DPOS节点投票权重，是由投票TOKEN数与总量TOKEN数计算而来，投票TOKEN数越多，权重就越高，则获得出块权的机会越高。

4) 为什么添加挖矿模板时需要两组密钥？  
答：挖矿模板中有两个参数，一个是挖矿私钥，用于BLOCK签名使用，另一个是奖励TOKEN花费地址，有该地址的私钥，才可以花费奖励的TOKEN，这两组密钥不能相同，主要基于安全性考虑，挖矿私钥是在挖矿节点保存，有可能被泄露，所以这个私钥是不安全的，而另一个参数为奖励花费地址，不需要给出私钥，只要私钥保存好，奖励的TOKEN就是安全的，所以使用两组可以提高安全性。
```
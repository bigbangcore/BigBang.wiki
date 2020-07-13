# 接入测试网

## 编译分支
使用v2.1-testnet-met分支  
切换到指定分支后编译出可执行文件  
```
git clone https://github.com/bigbangcore/BigBang.git
cd  BigBang
git checkout v2.1-testnet-met
./INSTALL.sh testnet
```   
详细步骤请参考 [获得源码](https://github.com/bigbangcore/BigBang/wiki/Source-Installation)  

## 配置文件
bigbang.conf
```
listen4
statdata
logfilesize=200
addfork=000038731942c3096b32df1c39e1dae1c163a392158d666582a7abf751cca2d0
addnode=18.182.192.156
addnode=18.138.93.175:9905
addnode=18.139.37.48:9905
dbpallowip=*
prcallpwip=*
```
想获得测试币请联系社区
## 启动主链
./bigbang -daemon
* 注意：windows操作系统中，在当前目录下执行程序，“./bigbang”命令换成“bigbang”，下同  

## 向钱包导入私钥
```
./bigbang importprivkey 8102db22dcc095d4d685613ca89a5d938e2de39954b5aa46f975ded23d9c9d69 123456  
./bigbang importprivkey 27ee1dce5fe525a38ffb3ee1515206451fde7443e422cc9a26ae0d65766eb608 123456  
./bigbang importprivkey 1f6c18ed562d9585de0a43cdefc551bdd1b82878cbb11c3b91209d0eff985b73 123456  
./bigbang importprivkey 4414d207483bee46fc116b57925efa26e5313782af19a9ba34c9d805b8ee25d2 123456  
./bigbang importprivkey 9df809804369829983150491d1086b99f6493356f91ccc080e661a76a976a4ee 123456  
./bigbang importprivkey bf0ebca9be985104e88b6a24e54cedbcdd1696a8984c8fdd7bc96917efb5a1ed 123456  
```

* 说明：这里也可以通过./bigbang makekeypair命令重新创建密钥对，然后将私钥导入钱包  

## 解锁钱包
```
./bigbang unlockkey 5a8c3b6c9c82508f47084f3d2b55ed29ffbf3ab4f5709f9fca2e6052ac191de2 123456  
./bigbang unlockkey 8656f962ae73724ea2234e6aa5ea38d059b1e702c8d6d6fcfbdde2cda66d39e4 123456  
./bigbang unlockkey abe946e6cc8f250d744936c04cf35730b8107937abd9ec5f721b1c94c34d8952 123456  
./bigbang unlockkey fb8b609486b2e77400cbfacf0121079596d8ae520223c299494cee5e4001a049 123456  
./bigbang unlockkey da915f7d9e1b1f6ed99fd816ff977a7d1f17cc95ba0209eef770fb9d00638b49 123456  
./bigbang unlockkey 575f2041770496489120bb102d9dd55f5e75b0c4aa528d5762b92b59acd6d939 123456  
```

## 获得钱包地址
```
./bigbang getpubkeyaddress 5a8c3b6c9c82508f47084f3d2b55ed29ffbf3ab4f5709f9fca2e6052ac191de2   
1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h--钱包地址1  

./bigbang getpubkeyaddress 8656f962ae73724ea2234e6aa5ea38d059b1e702c8d6d6fcfbdde2cda66d39e4  
1wgwpv9pdwbezqz6ptv405sxhb783htn5d97278jee9stwrqsat385v1y--钱包地址2  

./bigbang getpubkeyaddress abe946e6cc8f250d744936c04cf35730b8107937abd9ec5f721b1c94c34d8952  
1aa4mvgwm3gdq4qzcv6nkey8gq0r5fwtcr0v4jx0d4p7wssj6x6nhj7kw--钱包地址3  

./bigbang getpubkeyaddress fb8b609486b2e77400cbfacf0121079596d8ae520223c299494cee5e4001a049  
196g02g2yxs64k6e24c155bprjtage881szxcp03mwys8d530hfxyqk7f--钱包地址4  

./bigbang getpubkeyaddress da915f7d9e1b1f6ed99fd816ff977a7d1f17cc95ba0209eef770fb9d00638b49  
1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm--钱包地址5  

./bigbang getpubkeyaddress 575f2041770496489120bb102d9dd55f5e75b0c4aa528d5762b92b59acd6d939  
177cxdb2s5ewp4nwdaanc9c3nbsfxb79d22xj14a8jr27eg90bxbqh4eb--钱包地址6  
```

## 添加挖矿模板
```
./bigbang addnewtemplate mint "{\"mint\":\"5a8c3b6c9c82508f47084f3d2b55ed29ffbf3ab4f5709f9fca2e6052ac191de2\",\"spent\":\"1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h\"}"  
20g02cqqm3hq4txc78b5taeh8x4g88f3vg7t13g2zq232yfz340p0vzh8  
```
 
## 开始挖矿
```
./bigbang miner 1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h   8102db22dcc095d4d685613ca89a5d938e2de39954b5aa46f975ded23d9c9d69  
```

## 获得某个高度区块的hash，我们创建的fork将基于该hash
```
./bigbang getblockhash 10  
[  
    "0c06b82cf444a8b0bf02515f347afc3dd4693d36c69bb7fe94b1797f633d53c8"  
]  
```

## 根据预定支链信息生成支链 ID 和支链参数数据
```
./bigbang makeorigin 0c06b82cf444a8b0bf02515f347afc3dd4693d36c69bb7fe94b1797f633d53c8 1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h 100000000 BigBangA BA 15  
{  
    "hash" : "557384528669a894e14afe48725ef2b243f6dba3d0735b71effc21adf3bbc783",  
    "hex" :  "010000ff12ffe45cc8533d637f79b194feb79bc6363d69d43dfc7a345f5102bfb0a844f42cb8060c0000000000000000000000000000000000000000000000000000000000000000708001000000e10842696742616e6741e20242414301a46400000000000000a5c0e1e40000000000e62101e21d19ac52602eca9f9f70f5b43abfff29ed552b3d4f08478f50829c6c3b8c5ac78f49a251e0d1a3780dcd60470bcc4cf5fad86ea9acdbe48f1267ecff85940992880a0000000100000112ffe45c0000000000000000000000000000000000000000000000000000000000000000000000000001e21d19ac52602eca9f9f70f5b43abfff29ed552b3d4f08478f50829c6c3b8c5a00407a10f35a000000000000000000000842696742616e67410000405f48ea67d62d714e35929f864e74ccbe89bc9512c0ed8b739ee0f0f2a8c12a5fec472051a45be8175bd71b25d7b6b4c4129f790d92804f527d2da6208deaf104"  
}  
```

## 添加创建支链模板
* 命令：./bigbang addnewtemplate fork '{"redeem":"赎回地址","fork":"上一步生成的支链 ID"}'  
```
./bigbang addnewtemplate fork "{\"redeem\":\"1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h\",\"fork\":\"557384528669a894e14afe48725ef2b243f6dba3d0735b71effc21adf3bbc783\"}"  
20c07j7pt2faqc7xspvz8c2qx1xp2zhsenx1379cjjd9xvrnph1kx8gj8  
```

## 创建分叉交易
```
./bigbang sendfrom 20g02cqqm3hq4txc78b5taeh8x4g88f3vg7t13g2zq232yfz340p0vzh8  20c07j7pt2faqc7xspvz8c2qx1xp2zhsenx1379cjjd9xvrnph1kx8gj8 1000 5 -d=010000ff12ffe45cc8533d637f79b194feb79bc6363d69d43dfc7a345f5102bfb0a844f42cb8060c0000000000000000000000000000000000000000000000000000000000000000708001000000e10842696742616e6741e20242414301a46400000000000000a5c0e1e40000000000e62101e21d19ac52602eca9f9f70f5b43abfff29ed552b3d4f08478f50829c6c3b8c5ac78f49a251e0d1a3780dcd60470bcc4cf5fad86ea9acdbe48f1267ecff85940992880a0000000100000112ffe45c0000000000000000000000000000000000000000000000000000000000000000000000000001e21d19ac52602eca9f9f70f5b43abfff29ed552b3d4f08478f50829c6c3b8c5a00407a10f35a000000000000000000000842696742616e67410000405f48ea67d62d714e35929f864e74ccbe89bc9512c0ed8b739ee0f0f2a8c12a5fec472051a45be8175bd71b25d7b6b4c4129f790d92804f527d2da6208deaf104  
5ce764263a62c6687ea8bb8b5d12e054dfb483f1896f16fb6cbb31a4b6a6c81b  
```

## 重新启动  
```
./bigbang stop
./bigbang -addfork=557384528669a894e14afe48725ef2b243f6dba3d0735b71effc21adf3bbc783 -daemon
```

## 列出所有分支
```
./bigbang listfork  
[  
    {  
        "fork" : "557384528669a894e14afe48725ef2b243f6dba3d0735b71effc21adf3bbc783",  
        "name" : "BigBangA",  
        "symbol" : "BA",  
        "isolated" : true,  
        "private" : false,  
        "enclosed" : false,  
        "owner" : "1w8ehkb2jc0qcn7wze3tv8enzzwmytn9b7n7gghwfa219rv1vhhd82n6h"  
    },  
    {  
        "fork" : "92099485ffec67128fe4dbaca96ed8faf54ccc0b4760cd0d78a3d1e051a2498f",  
        "name" : "BigBang Network",  
        "symbol" : "BIG",  
        "isolated" : true,  
        "private" : false,  
        "enclosed" : false,  
        "owner" : "1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm"  
    }  
]  
```

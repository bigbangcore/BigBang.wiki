# Introduction

Multi-signature occurs on a transaction from a multi-signature template address to another address. This transaction is called a multi-signature transaction.

About how to create a multi-signature template, see [create multisig](https://github.com/bigbangcore/BigBang/wiki/JSON-RPC#create-multisig) and [Create weighted-multisig](https://github.com/bigbangcore/BigBang/wiki/JSON-RPC#create-weighted-multisig)

# Component

In a multi-signature transaction, the column `vchSig` contains two parts. One is the multi-signature template content and the other is the multi-signature.
```
           template    signature
vchSig: |____________|___________|
```

## Template

Template content is a binary string. Its length depends on the number of public keys in the template.
**Maximum number of keys is 255**
Details follow:
```
            required   keys-length  1st-public-key  1st-key-weight      nth-public-key  nth-key-weight
template: |__________|____________|_______________|_______________|...|_______________|_______________|
             1 byte      1 byte       32 bytes        1 byte               32 bytes        1 byte
```
 - `required` is the least weight sum of signed keys.
 - `keys-length` is the length of public keys.
 - `nth-public-key` is the public key that could be signed.
 - `nth-key-weight` is the weight of this key.

**As a public key is 32 bytes, think of it as uint256. Then the keys sequence depends on two little-endian uint256 comparisons.**

**Possible implementation:**
```C++
    // uint256 is uint[8]
    bool operator<(const uint256& a, const uint256& b)
    {
        for (int i = 31; i >= 0; i--)
        {
            if (a[i] < b[i])
                return true;
            else if (a[i] > b[i])
                return false;
        }
        return false;
    }
```

## Signature
Signature contains three parts:
```
                          index                     R            S
signature: |_________________________________|____________|____________|
             (keys-length - 1) / 8 + 1 bytes    32 bytes     32 bytes
```

 - `index` is a bitmap of participation keys in order. If `index` looks a uint8 array `idx[]`, set the position `n` public key: `idx[n / 8] & (1 << (n % 8))`.
 - `R = Ri + ... + Rj = (ri + ... + rj) * B`.
   + `Ri + Rj` is the point addition of ed25519.
   + `(ri + ... + rj)` is `scalar + scalar (mod L)` of ed25519.
   + `B` is the base point of ed25519.
   + `*` is the scalar multiply of ed25519.
   + `ri = Hash(Hash(si,pi),M)`
     * `Hash` is blake2b algorithm.
     * `si` is the 32-bytes private key.
     * `pi` is the 32-bytes public key.
     * `M` is the content to be signed. In a transaction, it's the Hash(IO-Stream(version,type,timestamp,lockuntil,anchor,input,sendto,amount,txfee,data)), see[IO-Stream](https://github.com/bigbangcore/BigBang/wiki/IO-Stream):
```
        version: uint16
        type: uint16
        timestamp: uint32
        lockuntil: uint32
        anchor: uint256
        input: vector<out> (out: uint256 + uint8)
        sendto: uint8 + uint256
        amount: int64
        txfee: int64
        data: vector<uint8>
```

 - `S = Si + ... + Sj`
   + `Si + ... + Sj` is `scalar + scalar (mod L)` of ed25519.
   + `Si = ri + Hash(X,apk,M) * hi * si`
     * `ri + Hash(X,apk,M) * hi * si` is `scalar + scalar (mod L)` and `scalar * scalar (mod L)` of ed25519.
     * `ri = Hash(Hash(si,pi),M)`
     * `X` is a fixed value in this signature by signers and verifiers. In a transaction, it's the *hash anchor*.
     * `apk = Hash(p1,p1,...,pn) * A1 + ... + Hash(pn,p1,...,pn) * An`
     * `hi = Hash(pi,p1,...,pn)`
     * `Ai` is the ed25519 point of `pi`

# Verify
 - `S = Si + ... + Sj`
 - `S = (ri + Hash(X,apk,M) * hi * si) + ... + (rj + Hash(X,apk,M) * hj * sj)`
 - `SB = Si * B + ... + Sj * B`
 - `SB = (ri + Hash(X,apk,M) * hi * si) * B + ... + (rj + Hash(X,apk,M) * hj * sj) * B`
 - `SB = (r1 + ... + rn) * B + Hash(X,apk,M) * (h1 * A1 + ... + hn * An)`
 - `SB = R + Hash(X,apk,M) * (h1 * A1 + ... + hn * An)`

# Example(test net)
 - create a 3-2 multi-sign template
   + key showed by **number** in RPC, and **little-endian** in memory.
   + key1:
     * privkey(number): `fdabf1e2df3ebe7ca5d200621a829c2e0501fb6cac2e5b59098d64df08ba604f`
     * pubkey(number): `4327f712ad335571a8d88c1f636f5f132059a82d3df5d3cfa40be46cb46474e4`
     * privkey(little-endian): `4f60ba08df648d09595b2eac6cfb01052e9c821a6200d2a57cbe3edfe2f1abfd`
     * pubkey(little-endian): `e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743`
   + key2:
     * privkey(number): `f6ba539b65fa354b15a39c4b605fa22130dea6ec86080280a6141365f46556f9`
     * pubkey(number): `76467feec9d82e905b9ed1f71cd2086037cd69726c345b81b1a47da08ec94ca7`
     * privkey(little-endian): `f95665f4651314a680020886eca6de3021a25f604b9ca3154b35fa659b53baf6`
     * pubkey(little-endian): `a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
   + key3:
     * privkey(number): `e285c8a2742685afe8a7eb94203b88eedbeba22f4d61a922a10a22da5372382e`
     * pubkey(number): `5ed97dca3e36c87d2b374427382d4792cf67177b9acc51be1c54870ad8db8bdf`
     * privkey(little-endian): `2e387253da220aa122a9614d2fa2ebdbee883b2094eba7e8af852674a2c885e2`
     * pubkey(little-endian): `df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e`
   + create a simple multi-sign tempate by RPC command: `addnewtemplate multisig '{"required": 2, "pubkeys": ["4327f712ad335571a8d88c1f636f5f132059a82d3df5d3cfa40be46cb46474e4", "5ed97dca3e36c87d2b374427382d4792cf67177b9acc51be1c54870ad8db8bdf", "76467feec9d82e905b9ed1f71cd2086037cd69726c345b81b1a47da08ec94ca7"]}'`
   + the address of template: `2080emf7vmxk9h2q7st167762yctee7ekdp4znc66jyty1q0n9qr07teg`
   + the content of template(hex): `020300000000000000e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f7274301df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e01a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f467601`
   + the structure of template：
```json
        {
            "isvalid" : true,
            "addressdata" : {
                "address" : "2080emf7vmxk9h2q7st167762yctee7ekdp4znc66jyty1q0n9qr07teg",
                "ismine" : true,
                "type" : "template",
                "template" : "multisig",
                "templatedata" : {
                    "type" : "multisig",
                    "hex" : "0200020300000000000000e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f7274301df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e01a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f467601",
                    "multisig" : {
                        "required" : 2,
                        "addresses" : [
                            "1wht69d3cwg5t9kykymyjva2s409nyvv33y6dha3hamstt4qq4x1j9xmk",
                            "1vy5xqp0agxa1sfjhsjd7p5v7sy94eb9r4x23eavxs0v3xjkxv5fc4pry",
                            "1mx6ck3n0fpjb30av6hp74ted6xg0hmgwyz8swpwg5vcckvkz8sv9zedy"
                        ]
                    }
                }
            }
        }
```
 - create a transaction from the template address
   + RPC command createtransaction: `createtransaction 2080emf7vmxk9h2q7st167762yctee7ekdp4znc66jyty1q0n9qr07teg 1he2g9tysqdxcbd07dewejgq2pa9bpze0n14vz25ysmxes7bg7edmzjta 1`
   + return the content of transaction (hex): `0100000010f9f65d00000000d4a8f445791e35471b69254e444a4eac2e2448f57b420a6535f935c30000000001fef6ba85e3e0dafd223f2f23453b5b82cb121bb6cc03ce2c2b4b580bfdf8f65d00018b8504ebd9bb7ac5b4076bb8e942e2b292bb7dc0a849bf88becd3aec9d703b9b40420f000000000064000000000000000000`
   + the struct of transaction：
```json
        {
            "txid" : "5df6f9101b47948876d5cd2d2fb2a269bd3c118918bfe8b8c73925abca515bce", (小端数字hex)
            "version" : 1,
            "type" : "token",
            "time" : 1576466704,
            "lockuntil" : 0,
            "anchor" : "00000000c335f935650a427bf548242eac4e4a444e25691b47351e7945f4a8d4", (小端数字hex)
            "vin" : [
                {
                    "txid" : "5df6f8fd0b584b2b2cce03ccb61b12cb825b3b45232f3f22fddae0e385baf6fe", (小端数字hex)
                    "vout" : 0
                }
            ],
            "sendfrom" : "2080emf7vmxk9h2q7st167762yctee7ekdp4znc66jyty1q0n9qr07teg",
            "sendto" : "1he2g9tysqdxcbd07dewejgq2pa9bpze0n14vz25ysmxes7bg7edmzjta",
            "amount" : 1.000000,
            "txfee" : 0.000100,
            "data" : "",
            "sig" : "",
            "fork" : "00000000c335f935650a427bf548242eac4e4a444e25691b47351e7945f4a8d4", (小端数字hex)
            "confirmations" : 0
        }
```
 - the public data in multi-sign:
   + sort keys by number(number):
     * `4327f712ad335571a8d88c1f636f5f132059a82d3df5d3cfa40be46cb46474e4`
     * `5ed97dca3e36c87d2b374427382d4792cf67177b9acc51be1c54870ad8db8bdf`
     * `a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
   + X: is the anchor of transaction: `d4a8f445791e35471b69254e444a4eac2e2448f57b420a6535f935c300000000`
   + M: is the signature hash of transaction
     * IOStream(version,type,timestamp,lockuntil,anchor,input,sendto,amount,txfee,data): `0100000010f9f65d00000000d4a8f445791e35471b69254e444a4eac2e2448f57b420a6535f935c30000000001fef6ba85e3e0dafd223f2f23453b5b82cb121bb6cc03ce2c2b4b580bfdf8f65d00018b8504ebd9bb7ac5b4076bb8e942e2b292bb7dc0a849bf88becd3aec9d703b9b40420f0000000000640000000000000000`
     * Hash(IOStream(version,type,timestamp,lockuntil,anchor,input,sendto,amount,txfee,data)): `e1a2efd3c09bf01a766820033fde0a29a0ef43ad2e73246e445efa2545105865`
   + apk: 
     * p1: `e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743`
     * (p1,p1...pn): `e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ea74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * Hash(p1,p1...pn): `a0757a648c8ef2b82d9a153a779399557a73c389ee9ff160ad110e43c067207b`
     * Hash(p1,p1...pn) mod L: `25aac1d9d3d87150515050c560be80c37973c389ee9ff160ad110e43c067200b`
     * Hash(p1,p1,...,pn) * A1: `a760c774da8f871d6971bc610dbca9d9ed4a29bc00ad2531a1b728685ce6c7be`
     * apk = Hash(p1,p1,...,pn) * A1: `a760c774da8f871d6971bc610dbca9d9ed4a29bc00ad2531a1b728685ce6c7be`
     * p2: `df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e`
     * (p2,p1...pn): `df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ee47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ea74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * Hash(p2,p1...pn): `5eac3e7386f7cd4467c90e9e804b35fa545bc570c9a436bc793667f7b653fa73`
     * Hash(p2,p1...pn) mod L: `e3e085e8cd414ddc8a7f49296a761c68545bc570c9a436bc793667f7b653fa03`
     * Hash(p2,p1,...,pn) * A2: `8d410ee83a223b1668df25240000e0815807fe1408dd46fe9200d3442d28c09f`
     * apk = Hash(p1,p1,...,pn) * A1 + Hash(p2,p1,...,pn) * A2: `824ba6b4f5f585f651152e054055eba812d96e03beee73e34e83abe9d1d0bf21`
     * p3: `a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * (p3,p1...pn): `a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ea74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * Hash(p3,p1...pn): `47b0382b22b04d5d691df1dc85ffd95d13ec9b8fa338de10b90a2a475aa90391`
     * Hash(p3,p1...pn) mod L: `f23c94e63434a844e0993c22b23603a212ec9b8fa338de10b90a2a475aa90301`
     * Hash(p3,p1,...,pn) * A3: `0396607b1bf894c2c378525dc742786749600b864bae4d766e87a0fc4d0f4e23`
     * apk = Hash(p1,p1,...,pn) * A1 + Hash(p2,p1,...,pn) * A2 + Hash(p3,p1,...,pn) * A3: `7ef0f4dbdfeb542e136595fc4f525ca113e27dc33191ae2c56231bb6f61260a1`
   + Hash(X,apk,M)
     * (X,apk,M): `d4a8f445791e35471b69254e444a4eac2e2448f57b420a6535f935c3000000007ef0f4dbdfeb542e136595fc4f525ca113e27dc33191ae2c56231bb6f61260a1e1a2efd3c09bf01a766820033fde0a29a0ef43ad2e73246e445efa2545105865`
     * Hash(X,apk,M): `2a96fbcf25a41743ab01484c2af87c48107e2a1a0fe8a4d98b0c1754630400c1`
     * Hash(X,apk,M) mod L: `0ea77574e9fe3a229fa7aca8ba41094e0f7e2a1a0fe8a4d98b0c175463040001`
 - key `5ed97dca3e36c87d2b374427382d4792cf67177b9acc51be1c54870ad8db8bdf`的签名:
   + r2 = Hash(Hash(s2,p2),M)) mod L
     * (s2,p2): `2e387253da220aa122a9614d2fa2ebdbee883b2094eba7e8af852674a2c885e2df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e`
     * Hash(s2,p2): `0312bb011c122ddc3964172049401b07cde497bad55a4bdebc50904f4c1428b2`
     * (Hash(s2,p2),M): `0312bb011c122ddc3964172049401b07cde497bad55a4bdebc50904f4c1428b2e1a2efd3c09bf01a766820033fde0a29a0ef43ad2e73246e445efa2545105865`
     * Hash(Hash(s2,p2),M)): `dc91cd315400b80fe5b103e3e5a757a415a9bab62dcbc5a5eb3e619ea7324493`
     * Hash(Hash(s2,p2),M)) mod L: `871e29ed668412f75b2e4f2812df80e814a9bab62dcbc5a5eb3e619ea7324403`
   + h2 = Hash(p2,p1,...,pn) mod L
     * (p2,p1,...,pn): `df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ee47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ea74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * Hash(p2,p1,...,pn): `5eac3e7386f7cd4467c90e9e804b35fa545bc570c9a436bc793667f7b653fa73`
     * Hash(p2,p1,...,pn) mod L: `e3e085e8cd414ddc8a7f49296a761c68545bc570c9a436bc793667f7b653fa03`
   + s2 = s2 mod L: `6fc3a3ef4b3fa8bd07597505d59d0891ef0b8a8b1ebea4aeeb1217d8abaf730e`
   + S2 = (r2 + H(X,apk,M) * h2 * s2) mod L
     * (Hash(X,apk,M) * h2) mod L: `9bf54f59c15cedf37ecaaeec8a11daebbbacb18aace10001eeb3c35ed8c2b30d`
     * (Hash(X,apk,M) * h2 * s2) mod L: `597316758d28ca74d942570300e7cfb8604c7ab11ad4de0d1d963cfa63406301`
     * (r2 + Hash(X,apk,M) * h2 * s2) mod L: `e0913f62f4acdc6b3571a62b12c650a175f53468489fa4b308d59d980b73a704`
   + R2 = r2 * B: `26abc21d7d8b1a7db7f88d27aa8acae09b79157161c5c938aeca009d387ece47`
   + index = 2: `02`
   + R = R2: `26abc21d7d8b1a7db7f88d27aa8acae09b79157161c5c938aeca009d387ece47`
   + S = S2: `e0913f62f4acdc6b3571a62b12c650a175f53468489fa4b308d59d980b73a704`
   + sign = template + multisig: `020300000000000000e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f7274301df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e01a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676010226abc21d7d8b1a7db7f88d27aa8acae09b79157161c5c938aeca009d387ece47e0913f62f4acdc6b3571a62b12c650a175f53468489fa4b308d59d980b73a704`
 - key `4327f712ad335571a8d88c1f636f5f132059a82d3df5d3cfa40be46cb46474e4`的签名:
   + r1 = Hash(Hash(s1,p1),M)) mod L
     * (s1,p1): `4f60ba08df648d09595b2eac6cfb01052e9c821a6200d2a57cbe3edfe2f1abfde47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743`
     * Hash(s1,p1): `1e50c63a495a339b67e07e460757132c9662a75f4e7aa20c3585961787224612`
     * (Hash(s1,p1),M): `1e50c63a495a339b67e07e460757132c9662a75f4e7aa20c3585961787224612e1a2efd3c09bf01a766820033fde0a29a0ef43ad2e73246e445efa2545105865`
     * Hash(Hash(s1,p1),M)): `48dc253db06f8f54ef5d1a42a80ba9b87978a013eaa03c31c65ca19b7f24bf2d`
     * Hash(Hash(s1,p1),M)) mod L: `6e343a837ba96aa442242bfcea17eb8e7978a013eaa03c31c65ca19b7f24bf0d`
   + h1 = Hash(p1,p1,...,pn) mod L
     * (p1,p1,...,pn): `e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f72743df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95ea74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f4676`
     * Hash(p1,p1,...,pn): `a0757a648c8ef2b82d9a153a779399557a73c389ee9ff160ad110e43c067207b`
     * Hash(p1,p1,...,pn) mod L: `25aac1d9d3d87150515050c560be80c37973c389ee9ff160ad110e43c067200b`
   + s1 = s1 mod L: `528bb33edbdee53706dab3eee62ef60358723005c5b193ad9a91ccb7c9b52005`
   + S1 = (r1 + H(X,apk,M) * h1 * s1) mod L
     * (Hash(X,apk,M) * h1) mod L: `24712704197a377ca94735ef4e68c923a1f170d28ef2cdbf39f3e0e959b5180b`
     * (Hash(X,apk,M) * h1 * s1) mod L: `50383d3bfe021dfbc2a32397ab3243f7a66b40b99631b83d2c0a9deb18e29406`
     * (r1 + Hash(X,apk,M) * h1 * s1) mod L: `d19881615f4975472f2b57f0b7504f7120e4e0cc80d2f46ef2663e8798065404`
   + R1 = r1 * B: `3e86b691a41e922512ce9da5d75f27f0d44d25ba3dfe5768c7566e0d3ca1376b`
   + index = 2 | 1: `03`
   + R = R2 + R1: `2c087a282fcc887b45d19e14c06de7ae8ce93ea13bd276b6c538c100f215fb95`
   + S = S2 + S1: `b12ac1c353f651b3649cfd1bca16a01296d91535c9719922fb3bdc1fa479fb08`
   + sign = template + multisig: `020300000000000000e47464b46ce40ba4cfd3f53d2da85920135f6f631f8cd8a8715533ad12f7274301df8bdbd80a87541cbe51cc9a7b1767cf92472d382744372b7dc8363eca7dd95e01a74cc98ea07da4b1815b346c7269cd376008d21cf7d19e5b902ed8c9ee7f467601032c087a282fcc887b45d19e14c06de7ae8ce93ea13bd276b6c538c100f215fb95b12ac1c353f651b3649cfd1bca16a01296d91535c9719922fb3bdc1fa479fb08`
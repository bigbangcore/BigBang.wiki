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


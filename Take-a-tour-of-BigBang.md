# Take a tour of BigBang

After you have finished the process of the installation of BigBang, Now you can try to use BigBang simply.

Okay, Let's get started with BigBang in this pleasant tour.

## 1. Create a world that accommodates Bigbang

### 1.1 Create a directory in your user directory

The name of this folder is whatever you like. (Recommend: The name of folder is better not to contain any non-ASCII character)

```bash
# At this time, the name of folder is simply named bigbang
mkdir -p /home/[user-name]/bigbang
```

### 1.2 Create a configuration file

Create a configuration file in the folder that mentioned above.

The name of the configuration file is better called bigbang.conf(Although can be called by another name, but in this way, it should be explicitly specified by -conf parameter, which is not conducive to early learning).

The file contains a bunch of configurable items likes *.conf in other open source projects.

The simple example of the configuration file write down as follows:

```conf
cryptonightaddress=1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm
cryptonightkey=9f1e445c2a8e74fabbb7c53e31323b2316112990078cbd8d27b2cd7100a1648d
vssmpaddress=1965p604xzdrffvg90ax9bk0q3xyqn5zz2vc9zpbe3wdswzazj7d144mm
vssmpkey=c00f1c287f0d9c0931b1b3f540409e8f7ad362427df4a75286992cb9200096b1
rpcmaxconnections=200
maxconnections=200
listen4  # listen in P2P network layer
rpclisten4 # rpc server listen
rpcallowip=*.*.*.* # rpc ip white list. At this time,enable rpc client with any ip address to request rpc server
addgroup=f651b670515bf6cd35141afec0138344061614214e8d0c026184f926319c4d3c
dbname=bigbang
port=9901 # P2P listen port
rpcport=9902 # rpc listen port
testnet # enbale test network, if you want to configure real network please remove this option
```

You can copy the content written above to your created configuration file and save it.

**Additional information**: If you want to check more configurable items, you could run the command line as follows:

```bash
bigbang -help
```

It will display all of configurable items.

## 2. Use BigBang

### 2.1 Use one BigBang node on single physics machine

#### 2.1.1 Run BigBang

```bash
bigbang -debug -daemon -datadir=[you created folder in 1.1 section]

# example
bigbang -debug -daemon -datadir=/home/[user-name]/bigbang >> ~/bigbang.log
```

#### 2.1.2 Entry Bigbang CLI of RPC Client

Run command as follows:

```bash
bigbang-cli
```

Then, an interactive RPC client command interface shows up in front of your eyes.

All of the RPC command you can refer [this](https://github.com/bigbangcore/BigBang/wiki/JSON-RPC).

#### 2.1.3 Try Send Transaction

- First, you should import a privatekey that have some of money

```bash
importprivkey 8eaf3fbf3c79a58535bc3426d16356104891c4904e97ce3ba541bb53423cc89e 123456
```

If did not report some of errors when command returned and returned value is **ff2d3a109b53b4dc0b01f5a373bd88c3ed569afb2e76ab076a269ce9f90d008e**(public key according private key that imported), it might be import success.

And you can run command as follows:

```bash
getbalance
```

Then, you can see address **1hr00vyf9kgk6m1xberqfq6jpxq1rhfbkmftg22ywph9sp41t5qznwstq** have **300000000.000000** available money(token).

- Create your own address and key.

```bash
getnewkey [your password]

# example
getnewkey 123456
```

It will return your public key in hex string format, and you can run the command to get your address:

```bash
getpubkeyaddress [your pubkey]

# example
getpubkeyaddress ecc3191d22bb095bbeaff758f2b0cec282706f98826737aa125328760f7ab9a9
```

- Unlock Key(have money) to prepare for sending transaction

```bash
unlockkey ff2d3a109b53b4dc0b01f5a373bd88c3ed569afb2e76ab076a269ce9f90d008e 123456
```

- Send Transaction From an address to another address

In this case, I will show you send transaction(contains 50 tokens) from an address to your address.

```bash
sendfrom 1hr00vyf9kgk6m1xberqfq6jpxq1rhfbkmftg22ywph9sp41t5qznwstq [your address] 50
```

The command above will retuned transaction id when it success. You can use **gettransaction** command to get the detail information about the transaction.

- Check your address balance if received 50.0 tokens

```bash
getbalance -a=[your address]
```

It will display the json below when it success:

```json
[
    {
        "address" : "[your address hex format]",
        "avail" : 50.000000,
        "locked" : 0.000000,
        "unconfirmed" : 0.000000
    }
]
```

### 2.2 Run mutiply BigBang nodes on mutiply physics machine


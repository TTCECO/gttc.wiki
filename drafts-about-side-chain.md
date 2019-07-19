# 这是草稿！！！！

# 侧链挂接步骤 Why & How about side chain of TTC

* ！！！！千万注意，所有命令都是命令事例，不要直接使用，需要将期内的参数按照说明替换 ！！！
* ！！！！千万注意，所有命令都是命令事例，不要直接使用，需要将期内的参数按照说明替换 ！！！
* ！！！！千万注意，所有命令都是命令事例，不要直接使用，需要将期内的参数按照说明替换 ！！！


## 侧链的意义 Why TTC Mainnet need Side Chain

1. 首先，侧链的加入能够提高TTC系统的整体负载能力。区块链由于其本身的特点，交易的有序性及可验证性必然使得单一链的性能存在上限。通过多侧链的引入，我们可以极大的扩展系统的整体性能。现在，许多支持侧链的系统cosmos，或者将要支持侧链的系统如eth2.0，都存在性能方面的考量。

2. 对于业务而言，主链管理下的多侧链系统，我们可以更清晰的实现不同业务之间的分离。不同使用场景，不同实时性要求的系统之间互不影响。而且可插拔的侧链系统，进一步提高了系统的灵活性。

3. 对于矿工而言，侧链的挖矿的奖励主要由两部分组成，第一是通过提议表决的方式来获得主链矿工回报的一定比例分成。其具体比例在提议中写明，由超级节点表决决定是否通过。第二部分是侧链的使用者如Dapp，可以在主链上以提议表决的形式按照一定比例购买侧链上的资金，作为侧链的gas费用。这两部分奖励，都将按照侧链的出块情况，以TTC的形式支付给侧链的矿工在主链上的地址。总的来说，运行侧链之后，随着使用者的增多，租金的增加，侧链将会给矿工们带来额外的收益。（可以理解成类似eos的内存条租用所带来的的额外收益形式，这句话不用翻译）


## 超级节点准备工作

1. 超级节点首先升级到gttcv0.2.0以上的版本，完成部署，且已经与主链的完成同步，达到正常出块的状态。

2. 准备好侧链矿工所使用的的地址，生成方式同主链地址的生成方式。（可以将生成地址的前缀t0改为t1,其对应的私钥不变）注意每个主链的超级节点地址都需要一个单独的与之对应的侧链矿工地址，并生成keystore文件及密码备用。

3. 编译侧链所使用的的gttc版本，对应的分支为release/gttcv0.2.0_t1 

这个版本与主链的区别为显示的地址前缀，哈希值前缀均为t1.

## 步骤一， 超级节点指定自己的侧链矿工地址

每个超级节点，需要在主链上发布一个带有特殊附加信息的交易，来指定代表自己给某特定侧链挖矿的地址。

注意： 
1. 因为在侧链上的矿工奖励是在主链上发放的，所以侧链上的gas可认为是消耗品，且侧链的矿工地址balance将始终为0，所以不要用此地址来接收主链向侧链的充值。
2. 因为此地址会被用来发送侧链行为的确认交易，所以请不要频繁的在主链上使用此地址发起交易。
3. 此地址发送行为确认的交易过程gas会被退回，但因为交易本身的限制，请不要将主链上次地址内的TTC清零，最好能剩余大于10个TTC。

具体操作，在console中操作方式如下：
```shell
> eth.sendTransaction({from:eth.accounts[0],to:"76378fc59f3c5a69ee5ba6c23d525ae9f8421992",value:web3.toWei(10),data:web3.toHex("ufo:1:sc:setcb:0x3210000000000000000000000000000000000000000000000000000000000000:")})
```

参数说明：
```shell
// **为主链超级节点的地址** 
from: eth.accounts[0]

// **在准备工作中生成的侧链的超级节点地址，注意替换成自己的地址**
to: 76378fc59f3c5a69ee5ba6c23d525ae9f8421992 

// **这10个ttc为主链给代表自己的侧链地址发送确认交易的初始费用（这些TTC在正常的情况下不会被扣除，只用于计算）**
value: web3.toWei(10) 

// **表示此特殊交易是地址eth.accounts[0] 给侧链 0x3210000000000000000000000000000000000000000000000000000000000000 指定代表自己的侧链。**
data: web3.toHex("ufo:1:sc:setcb:0x3210000000000000000000000000000000000000000000000000000000000000:")  
```

## 步骤二，侧链启动，开始运行

将在准备工作的中创建，并在第一步中使用的地址的keystore文件放入到侧链使用的目录当中，如node_sidechain/ 。之后应该可以在node_sidechain/keystore/下找到形如 UTC--2019-07-18T09-36-31.512032000Z--5320d9e372c2d51cf1f166384142ace1198e32a2 的文件， 其内容为用密码加密之后的账户私钥。

启动侧链

```shell
gttc --datadir node_sidechain/ --sca -unlock '5320d9e372c2d51cf1f166384142ace1198e32a2' --password pass.txt --mine 
```

--sca 表示当前的链为侧链，在未特殊指定其主链的相关rpc接口地址时，系统会随机选取默认的一个官方的rpc地址作为其获取主链信息的接口。

侧链也可以自行指定其用来信息交互的主链rpc地址。具体设置如下，也可以用gttc --help来查看。

```shell
SIDE CHAIN FOR APP OPTIONS:
  --sca                    Side chain for App (dsc)
  --sca.mainrpcaddr value  Address of main chain
  --sca.mainrpcport value  Port of main chain rpc port (default: 0)
  --sca.period value       Period of each side chain block (default: 1)
```

启动后如果运行正常，则可以看到如下的日志信息。

```shell
INFO [07-09|16:50:29] Maximum peer count                       ETH=25 LES=0 total=25
INFO [07-09|16:50:29] Starting peer-to-peer node               instance=gttc/v0.1.8-unstable/linux-amd64/go1.12.5
INFO [07-09|16:50:29] Allocated cache and file handles         database=/root/node1/gttc/chaindata cache=768 handles=1024
INFO [07-09|16:50:29] Initialised chain configuration          config="{ChainID: 8123 Homestead: 1 EIP150: 2 EIP155: 3 EIP158: 3 Byzantium: 4 Constantinople: <nil> Engine: alien}"
INFO [07-09|16:50:29] Initialised alien configuration          config="{Period:1 Epoch:201600 MaxSignerCount:9 MinVoterBalance:+100000000000000000000 GenesisTimestamp:1554004800 SelfVoteSigners:[] SideChain:true MCRPCClient:<nil> PBFTEnable:false TrantorBlock:+5 TerminusBlock:<nil> LightConfig:<nil>}"
INFO [07-09|16:50:29] Initialising TTC protocol                versions="[63 62]" network=8123
INFO [07-09|16:50:29] Loaded most recent local header          number=0 hash=da8567…189484 td=1
INFO [07-09|16:50:29] Loaded most recent local full block      number=0 hash=da8567…189484 td=1
INFO [07-09|16:50:29] Loaded most recent local fast block      number=0 hash=da8567…189484 td=1
INFO [07-09|16:50:29] Regenerated local transaction journal    transactions=0 accounts=0
INFO [07-09|16:50:29] Starting P2P networking
INFO [07-09|16:50:31] UDP listener up                          self=enode://921cf0494bd56f917fb17efc18771ff50b13c023debf19d34ed045e97148fe308aef702da292162e47013fac1378ae1d3e6be3cc69b6c3f33c334a9f9fe727fc@[::]:30311
INFO [07-09|16:50:31] RLPx listener up                         self=enode://921cf0494bd56f917fb17efc18771ff50b13c023debf19d34ed045e97148fe308aef702da292162e47013fac1378ae1d3e6be3cc69b6c3f33c334a9f9fe727fc@[::]:30311
INFO [07-09|16:50:31] IPC endpoint opened                      url=/root/node1/gttc.ipc
INFO [07-09|16:50:32] Unlocked account                         address=t0e63ba3D1A74788c46931D0720f3339728c301a86
INFO [07-09|16:50:32] Transaction pool price threshold updated price=18000000000
INFO [07-09|16:50:32] Etherbase automatically configured       address=t0e63ba3D1A74788c46931D0720f3339728c301a86
INFO [07-09|16:50:32] Starting mining operation
INFO [07-09|16:50:32] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=115.733µs
```

注意：
1. 此时主链和侧链是单向的信息传递，侧链能够接受主链的信息，根据主链的出块时间及顺序完成自身的出块
2. 此日志中显示的为本侧链的当前block的高度，而非主链的block的高度。


## 步骤三，第一次提议/表决。实现主链对于这个侧链的承认。

因为各个超级节点对于侧链的启动很难做到同时，所以在步骤二之后需要观察侧链的运行情况，在稳定之后再进行第三步，通过提议/表决的形式来让主链获知这个侧链的存在。也只有当主链通过提议表决的过程以后，这个运行中的侧链才能够跟主链建立双向联系。

提议由TTC官方发起，并支付提议所需押金，命令的事例如下：

```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:proposal:proposal_type:4:sccount:3:screward:10:schash:0x3210000000000000000000000000000000000000000000000000000000000000:vlcnt:10")})
```

参数说明：
```shell
// 4表示这是一个添加侧链的提议
proposal_type:4

// 3表示侧链在每个主链的每个时间区域所出块的次数，在主链出1个块的时间内，本条侧链应该出3个块。
// 如果所出块没有到3，则只能按照规则获取一定比例的出块奖励。只有成功出三个，才能够获得百分之百的矿工奖励+租金奖励。
sccount:3

// 10表示本条侧链所占的矿工奖励，为所有矿工奖励的千分之10. 
screward:10

// 下面参数是这个侧链的标志位 
schash:0x3210000000000000000000000000000000000000000000000000000000000000

// 表示本次提议到投票结束的期间主链运行的轮数，这个值通常让表决的时间在3-7天，此处10仅为事例（大约10分钟）
vlcnt:10
```

在提议的交易被提交以后，系统会扣除提议者10000TTC作为押金，直到表决结束。表决结束之后，无论表决的结果是否成功，押金均会归还。

表决：请各个超级节点用自身的地址来发起表决交易，表决是否通过，按照提议到期时，所有参与表决并同意的节点所代表的票数，是否能超过总票数的2/3。
表决的事例如下：

```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0:decision:yes")})
```

参数说明：

```shell
// 上述实例中的 hash值 t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0 为提议交易的hash值，会在提议之后，由提议方给出。超级节点可以根据自己的意愿进行表决。
hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0

// 超级节点替自己的支持者，对此提议作出表决。如果在规定期限内未表决，视为等同于decision:no
decision:yes
```

上述内容中的hash值，为提议交易的hash值。

## 步骤三，第二次提议/表决。实现对于测连的充值操作。

提议由TTC官方发起，并支付提议所需押金，命令的事例如下：
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:proposal:proposal_type:8:scrt:0x74883A82Eb05c1EFfF9C40F6101b7D8E7DE52504:scrf:15000:scrr:100:scrl:1000000:schash:0x4210000000000000000000000000000000000000000000000000000000000000:vlcnt:10")})
```
参数说明：
```shell
// 充值操作
proposal_type:8

// 充值的目标地址，注意这里采用的前缀并无特定规定，地址所属的侧链，由schash中标志的侧链决定，并非由这里的前缀决定。
scrt:0x74883A82Eb05c1EFfF9C40F6101b7D8E7DE52504

// 充值的TTC金额
scrf:15000

// 充值的兑换比例
scrr:100

// 租金发放周期
scrl:1000000

// 侧链标志
schash:0x4210000000000000000000000000000000000000000000000000000000000000

// 表示本次提议到投票结束的期间主链运行的轮数，这个值通常让表决的时间在3-7天，此处10仅为事例（大约10分钟）
vlcnt:10
```

表决： 有各个超级节点表决
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0:decision:yes")})
```

## 第三次提议/表决，修改侧链对于主链的奖金分配比例。
这次表决应该在测连已经能够稳定运行之后进行。 

提议由TTC官方发起，并支付提议所需押金，命令的事例如下：
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:proposal:proposal_type:4:sccount:1:screward:200:schash:0x4210000000000000000000000000000000000000000000000000000000000000:vlcnt:5")})
```
参数说明同步骤一。

表决： 有各个超级节点表决
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0:decision:yes")})
```

## 备注
需要注意，在主链地址上的ttc仅在主链的地址上存在。


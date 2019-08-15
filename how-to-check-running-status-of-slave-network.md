# Check Running Status of Slave Network

## Step 1: Find Slave Block Height on Mainnet

The block height of slave net can be found on **Mainnet**.

```shell
./gttc attach your_mainnet_node/gttc.ipc 

> alien.getSnapshot().sideChainRecord["t03210000000000000000000000000000000000000000000000000000000000000"].maxHeaderNumber

298280

```

The number show above **298280** is the max block height received by **Mainnet** from **Slavenet** right now.
(consider the cross chain transaction delay, current slave net block height should be higher than this)

## Step 2: Check Slave Block Height from local Slave Node
The block height of slave net can be found on **Slavenet**.

```shell
./gttc-t1 attach your_slave_node/gttc.ipc 

>  eth.blockNumber

298283

```
The log of slave node should like follow:

```shell
INFO [07-30|04:03:27] Commit new mining work                   number=298560 txs=0   uncles=0 elapsed=234.015µs
WARN [07-30|04:03:27] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:28] Commit new mining work                   number=298560 txs=0   uncles=0 elapsed=267.823µs
WARN [07-30|04:03:28] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:28] Imported new chain segment               blocks=1   txs=0   mgas=0.000  elapsed=2.510ms   mgasps=0.000   number=295560 hash=484d1d…a8d650 cache=198.55kB
INFO [07-30|04:03:28] Commit new mining work                   number=298561 txs=0   uncles=0 elapsed=1.222ms
WARN [07-30|04:03:28] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:29] Imported new chain segment               blocks=1   txs=0   mgas=0.000  elapsed=2.393ms   mgasps=0.000   number=295561 hash=e30110…515caf cache=191.75kB
INFO [07-30|04:03:29] Commit new mining work                   number=298562 txs=0   uncles=0 elapsed=359.96µs
WARN [07-30|04:03:29] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:30] Commit new mining work                   number=298562 txs=0   uncles=0 elapsed=302.506µs
WARN [07-30|04:03:30] Block sealing failed                     err="unknown block"
INFO [07-30|04:03:31] Commit new mining work                   number=298562 txs=0   uncles=0 elapsed=278.207µs
WARN [07-30|04:03:31] Block sealing failed                     err=unauthorized
```

## Step 3 :If Slave Node Not Synced

Please replace --sca.mainrpcaddr "you_current_use_ip" --sca.mainrpcport you_current_use_port by any of follow address, restart this node, and add slave net peers.

* IP:`35.190.239.155` Port:`80/8501/8502/8503/8504`
* IP:`34.77.28.121` Port:`80/8501/8502`
* IP:`34.74.182.148` Port:`80/8501/8502`
* IP:`34.85.14.244` Port:`80/8501/8502/8503/8504`

If you prefer to use local RPC server(**recommend**), please make sure 
`alien,eth,net,web3` is contained in --rpcapi

** Slave Network enode list (NOT Mainnet)**

```shell
admin.addPeer("enode://67ede5fccd49d37e13984725142ba27af44f5bf6ffc8e31f271fb9ae0a847aa2b61e182a0fed2a419c6542702324f3426d06e67b44bce9232160d1592ace950d@35.243.161.121:30311")
admin.addPeer("enode://cca8b5e6b082a13bdd769b7f35b3e1cc19dff9041249c710c43f8d38073864b9b2dec495c4578ddb562248128536a59bdb5267e5cd0b19f49595ddc37977a26a@35.243.161.121:30312")
admin.addPeer("enode://7750a0d2d2b905aa95bbce1dbe0a48aa077ff19847ddd466c83ee05d3c01f5d0b40858466d71287489546aea7c173cdcc6b97c67e39b24826b03c6dc2eb8b123@35.243.161.121:30313")
admin.addPeer("enode://aaf5978703c2dca8ed7980c7da43caf8ceaea392a531feff3908b80f3f4af2a2f51630598ad8258b94b28a9a2b6951adca4fc498c86e0c23ed7f7f0fc8a46091@35.243.161.121:30314")


admin.addPeer("enode://ada3ef43b295aad615aaa1646e9cb0f0fa1d715fdb5314c8ae80b3c723dbdc73bbce8f2ff261ae82f26410ffecd1bd378960158666114d210f1063ec6d594097@35.200.80.194:30311")
admin.addPeer("enode://380b33cfdbf33836a1d72a19245ad72a2a82762ef62502e6892af7596579aae359a6a464b4fbe19c8c654911599fe7d766aeac3de9d95fb4b93ecad9f07565a1@35.200.80.194:30312")
admin.addPeer("enode://d14c73dd03c1e0c48e0f93451bb44f85aac57dc3a68f973b65b8bb1261f94d0806a5184bac912fb644285320651fa02439fd9e3694224add917b8aac943aaf9d@35.200.80.194:30313")
admin.addPeer("enode://9f1443b88f0b5a5023e451eca2b7b1138e857ed2b504bc7387c1b721915ccd56a55b08cb2efb2f6e0896cdbf737f22dbae6d995134b8d3f537e33be0e7441de7@35.200.80.194:30314")
admin.addPeer("enode://1981a505c59084f051b7c870211cdb3e026169fd805b4e46f8de09cf29370089d105d41db8e3d673d1d2a245b6b5e5d0ed1697918faf12aa421401a8f5781562@35.243.118.24:30321")


admin.addPeer("enode://c75a5a1d05e999f76a8acdaed67d0f66a5d28b419cf798df5b2a9dd71c9c9f65448997a63a2a7eb310ae8bd849288fd4d0b6d2873a7d156630dbc8e24f8a6da2@35.205.95.24:30311")
admin.addPeer("enode://9a0c622e409c95efd6c3a17fc8d11d9dcfd1b54efc2e953e371618a6e57ab91d4254bf6bf8328340e0724f2a0364a661e3b0d99da636b1a75d1e9f7874cff7ba@35.205.95.24:30312")
admin.addPeer("enode://8194510038957b9b90d11de43eea36ee6d2cfe345478737916eb0c578b89ff87e07da97d0bfa26b89c19ed2085e596fa7cf7f5367120e529687fe259aacbec6b@35.205.95.24:30313")
admin.addPeer("enode://7293850641a83e62dbb637c18bfc83ef8d23847ee36bed2677d7f9cb7298a95293402e882205f722bad79ff05c39a011fdbeff7c9a5ab21f8476eacb87cf4a58@35.205.95.24:30314")
```
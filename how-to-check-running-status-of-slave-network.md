# Check Running Status of Slave Network

### Find Block Height

The block height of slave net can be found on **Mainnet**.

```shell
./gttc attach your_mainnet_node/gttc.ipc 
Welcome to the Gttc JavaScript console!

instance: gttc/v0.2.0-stable/linux-amd64/go1.11.5
 modules: admin:1.0 alien:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0

> alien.getSnapshot().sideChainRecord["t03210000000000000000000000000000000000000000000000000000000000000"].maxHeaderNumber

295452

```

The number show above **295452** is the max block height received by **Mainnet** from **slavenet** right now.(consider the cross chain tx delay, current slave net block height should be some block higher than this)

### Check the slave number on log

**Notice** 

This step should do on the log file of **Slave Network** 
```shell
INFO [07-30|04:03:20] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=229.289µs
WARN [07-30|04:03:20] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:21] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=218.127µs
WARN [07-30|04:03:21] Block sealing failed                     err="unknown block"
INFO [07-30|04:03:22] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=256.212µs
WARN [07-30|04:03:22] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:23] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=320.021µs
WARN [07-30|04:03:23] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:24] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=245.832µs
WARN [07-30|04:03:24] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:25] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=211.673µs
WARN [07-30|04:03:25] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:26] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=232.423µs
WARN [07-30|04:03:26] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:27] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=234.015µs
WARN [07-30|04:03:27] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:28] Commit new mining work                   number=295560 txs=0   uncles=0 elapsed=267.823µs
WARN [07-30|04:03:28] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:28] Imported new chain segment               blocks=1   txs=0   mgas=0.000  elapsed=2.510ms   mgasps=0.000   number=295560 hash=484d1d…a8d650 cache=198.55kB
INFO [07-30|04:03:28] Commit new mining work                   number=295561 txs=0   uncles=0 elapsed=1.222ms
WARN [07-30|04:03:28] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:29] Imported new chain segment               blocks=1   txs=0   mgas=0.000  elapsed=2.393ms   mgasps=0.000   number=295561 hash=e30110…515caf cache=191.75kB
INFO [07-30|04:03:29] Commit new mining work                   number=295562 txs=0   uncles=0 elapsed=359.96µs
WARN [07-30|04:03:29] Block sealing failed                     err=unauthorized
INFO [07-30|04:03:30] Commit new mining work                   number=295562 txs=0   uncles=0 elapsed=302.506µs
WARN [07-30|04:03:30] Block sealing failed                     err="unknown block"
INFO [07-30|04:03:31] Commit new mining work                   number=295562 txs=0   uncles=0 elapsed=278.207µs
WARN [07-30|04:03:31] Block sealing failed                     err=unauthorized
```

###  **Command**

    ./gttc-t1 --datadir your_slave_network_node_dir/ --port 30312 --sca --sca.mainrpcaddr "34.74.182.148" --sca.mainrpcport 8501 -unlock '76378fc59f3c5a69ee5ba6c23d525ae9f8421992' --password pass.txt --mine

**Notice:**
1. replace "76378fc59f3c5a69ee5ba6c23d525ae9f8421992" by your own slave network miner address, which created in step 0.
2. write your password when you create account into pass.txt

### Official RPC server
If you do not have local RPC server, please choose one to replace the ip and port in sample code .
* IP:`35.190.239.155` Port:`80/8501/8502/8503/8504`
* IP:`34.77.28.121` Port:`80/8501/8502`
* IP:`34.74.182.148` Port:`80/8501/8502`
* IP:`34.85.14.244` Port:`80/8501/8502/8503/8504`

If you prefer to use local RPC server(**recommend**), please make sure 
`alien,eth,net,web3` is contained in --rpcapi

### Slave Network enode list (NOT Mainnet)
```shell
admin.addPeer("enode://61f22feba7bd39147630431a0001e4348d86c6cf78814901695d00f37601e66ab4e0c01d3eee21dc5b3619639d84a117d59bf6231bd8632cda7d3ee0e3452beb@35.200.80.194:30311")
admin.addPeer("enode://98fd1836015ac436fe29c39ccc14caf09fb174246398c4625c1fa2b83b27f25c7dcd0febc901b2f9139d39482ed0f97eecf8245111d230337d25cf93a0b1c302@35.200.80.194:30312")
admin.addPeer("enode://59cc31fc86023972df14c0238b3a70f89127c6c47051440ed926bb22d380a888246fda6a961bc03af5127d875ccf1351f03ac888c7df3f702f543feae55477aa@35.200.80.194:30313")
admin.addPeer("enode://3ffc7514f9528a313345836ea94b19a4c54d2e034139adcf3372379cd29bef793528cb9c1b6b23133322a01b8b21cc745a5cd6d994fe6115ae6b4cd8f0b94031@35.200.80.194:30314")

admin.addPeer("enode://3072c9ac8a0890119958ba6a1cc1825f65470e1f1dea17252bdb412e93e48cdb8f849d01d80af0df2fb8909c000980758211f9e49fddb2979dff9f74313f3336@35.205.95.24:30311")
admin.addPeer("enode://221c425050509da7e30dab69c78c30a32490677cd7389e80ae8c24251a9402a8b4d06703469c6227369d4500a506f6df62bdb42606c22384444d2a05e06388fc@35.205.95.24:30312")
admin.addPeer("enode://e0f6d91578989531d86b7e7c44a387e770b3987ba441fe06c396dbc29dbcde46c1c93d8ea28061765dbd050291fcbf1d5587d0d74d08c30b469cae8bc1aa80de@35.205.95.24:30313")
admin.addPeer("enode://1586bebc2524d92669f0bd93a2e509812d66cc53d397fbdc36b7986cff910b7b2401407462f5558fcfc7b68f36a8fcece5575a9d628aa7a0bf20238f331dea12@35.205.95.24:30314")

admin.addPeer("enode://ca535274576024a01a27d95c5adf708c93c741cefbde5acbceb382186e4dcb840129a66d358df95806d412ffb24aae55b223ff5ee5e42b034530d4f20132bc67@35.243.161.121:30311")
admin.addPeer("enode://e43bbd2461e0f899602e49a2cfc82d3601271d5b04050befc8586edf6fbd89b78deb214e0955caf82b684f5124bc7b695006876768352459b14b769b7f482016@35.243.161.121:30312")
admin.addPeer("enode://6e021bd4c8a720529096c943e603ec8cde3d8ab2852e4b4157f2214bff2ee69bfbe5efb797340f44278c3b1f622bc2a3d1e0a4f8bbb23ee8a317617e6fbb9e03@35.243.161.121:30313")
admin.addPeer("enode://adaa6a12dfa1360d178fbff577a13e20299a7f1a1a54419c030ad9136221094d4ac3ecb6ea44fb8f05d40e8b24d88632f8b5f6a58e20fd96c0a82238e96919f9@35.243.161.121:30314")
```
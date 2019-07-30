**DISCLAIMER:** TTC Foundation makes its contribution on a voluntary basis as a member of the TTC community and is not responsible for ensuring the overall performance of the software or any related applications. We make no representation, warranty, guarantee or undertaking in respect of the software or any related documentation, whether expressed or implied, including but not limited to the warranties or merchantability, fitness for a particular purpose and noninfringement. In no event shall we be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or documentation or the use or other dealings in the software or documentation. Any test results or performance figures are indicative and will not reflect performance under all conditions. Any reference to any third party or third-party product, service or other resource is not an endorsement or recommendation by TTC Foundation We are not responsible, and disclaim any and all responsibility and liability, for your use of or reliance on any of these resources. Third-party resources may be updated, changed or terminated at any time, so the information here may be out of date or inaccurate.

# **Step 0 : Preparation**

Download and build gttc from branch sc-t1, which is the gttc version for this t1 Slave Network. You can find more information about how to build gttc on [Building GTTC](https://github.com/TTCECO/gttc/wiki/Building-GTTC). 

**Notice:**
1. Make sure you are building sc-t1, **not** release/v0.2.0 (**Mainnet still use relase/v0.2.0**)
2. After building gttc, to avoid further confusion, rename 'gttc' to 'gttc-t1', (**gttc-t1 is used for deploy the slave network.**)

Afterward, you need to create a new miner address for slave network. If you are operating more than one Representative node, please make sure to build one new address for each Representative node. You can create miner address using TTC connect or the following command:

    ./gttc-t1 --datadir your_slave_network_node_dir/ account new

# **Step 1 : Setup Coinbase for Slave Network**

Each Representative should assign a miner address to delegate in order to mine on t1 slave network. This can be done through a customized transaction, signed by a Representative.

This need to be done by Representatives on **Mainnet** 

```shell
./gttc attach your_mainnet_node_dir/gttc.ipc 
> eth.sendTransaction({from:eth.accounts[0],to:"76378fc59f3c5a69ee5ba6c23d525ae9f8421992",value:web3.toWei(10),data:web3.toHex("ufo:1:sc:setcb:0x3210000000000000000000000000000000000000000000000000000000000000:")})
```

**Notice:**
replace "76378fc59f3c5a69ee5ba6c23d525ae9f8421992" by your own slave network miner address, which created in step 0.

# **Step 2 : Start Running Slave Network**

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
admin.addPeer("enode://61f22feba7bd39147630431a0001e4348d86c6cf78814901695d00f37601e66ab4e0c01d3eee21dc5b3619639d84a117d59bf6231bd8632cda7d3ee0e3452beb@35.190.239.155:30311")
admin.addPeer("enode://98fd1836015ac436fe29c39ccc14caf09fb174246398c4625c1fa2b83b27f25c7dcd0febc901b2f9139d39482ed0f97eecf8245111d230337d25cf93a0b1c302@35.190.239.155:30312")
admin.addPeer("enode://59cc31fc86023972df14c0238b3a70f89127c6c47051440ed926bb22d380a888246fda6a961bc03af5127d875ccf1351f03ac888c7df3f702f543feae55477aa@35.190.239.155:30313")
admin.addPeer("enode://3ffc7514f9528a313345836ea94b19a4c54d2e034139adcf3372379cd29bef793528cb9c1b6b23133322a01b8b21cc745a5cd6d994fe6115ae6b4cd8f0b94031@35.190.239.155:30314")
admin.addPeer("enode://3072c9ac8a0890119958ba6a1cc1825f65470e1f1dea17252bdb412e93e48cdb8f849d01d80af0df2fb8909c000980758211f9e49fddb2979dff9f74313f3336@34.77.28.121:30311")
admin.addPeer("enode://221c425050509da7e30dab69c78c30a32490677cd7389e80ae8c24251a9402a8b4d06703469c6227369d4500a506f6df62bdb42606c22384444d2a05e06388fc@34.77.28.121:30312")
admin.addPeer("enode://e0f6d91578989531d86b7e7c44a387e770b3987ba441fe06c396dbc29dbcde46c1c93d8ea28061765dbd050291fcbf1d5587d0d74d08c30b469cae8bc1aa80de@34.77.28.121:30313")
admin.addPeer("enode://1586bebc2524d92669f0bd93a2e509812d66cc53d397fbdc36b7986cff910b7b2401407462f5558fcfc7b68f36a8fcece5575a9d628aa7a0bf20238f331dea12@34.77.28.121:30314")
admin.addPeer("enode://ca535274576024a01a27d95c5adf708c93c741cefbde5acbceb382186e4dcb840129a66d358df95806d412ffb24aae55b223ff5ee5e42b034530d4f20132bc67@35.243.161.121:30311")
admin.addPeer("enode://e43bbd2461e0f899602e49a2cfc82d3601271d5b04050befc8586edf6fbd89b78deb214e0955caf82b684f5124bc7b695006876768352459b14b769b7f482016@35.243.161.121:30312")
admin.addPeer("enode://6e021bd4c8a720529096c943e603ec8cde3d8ab2852e4b4157f2214bff2ee69bfbe5efb797340f44278c3b1f622bc2a3d1e0a4f8bbb23ee8a317617e6fbb9e03@35.243.161.121:30313")
admin.addPeer("enode://adaa6a12dfa1360d178fbff577a13e20299a7f1a1a54419c030ad9136221094d4ac3ecb6ea44fb8f05d40e8b24d88632f8b5f6a58e20fd96c0a82238e96919f9@35.243.161.121:30314")

```

# **Step 3 : Add Slave Network to Main Network**

This need to be done by Representatives on **Mainnet** 
    
```shell
./gttc attach your_mainnet_node_dir/gttc.ipc 
> eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t0dde2f9ae9d23611bd4bc9b1f999e4acb600fe6f200266e82682e7d8c0b2214d3:decision:yes")})
```
# **Step 4 : Charge tgas for Slave Network**

This need to be done by Representatives on **Mainnet** 
    
```shell
./gttc attach your_mainnet_node_dir/gttc.ipc 
> eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t029ce4cc6c2f87ba5f8ec9353ace460d0606e9c61678278e12cc03a14afb762ba:decision:yes")})
```
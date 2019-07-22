**DISCLAIMER:**  TTC Foundation makes its contribution on a voluntary basis as a member of the TTC community and is not responsible for ensuring the overall performance of the software or any related applications. We make no representation, warranty, guarantee or undertaking in respect of the software or any related documentation, whether expressed or implied, including but not limited to the warranties or merchantability, fitness for a particular purpose and noninfringement. In no event shall we be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or documentation or the use or other dealings in the software or documentation. Any test results or performance figures are indicative and will not reflect performance under all conditions. Any reference to any third party or third-party product, service or other resource is not an endorsement or recommendation by TTC Foundation We are not responsible, and disclaim any and all responsibility and liability, for your use of or reliance on any of these resources. Third-party resources may be updated, changed or terminated at any time, so the information here may be out of date or inaccurate.


# Step 0 : Ready for Sidechain

Download and build gttc from branch/sc-t1, which is the gttc version for this t1 side chain. More information about build gttc, please follow the instructions on [Building GTTC](https://github.com/TTCECO/gttc/wiki/Building-GTTC), just make sure to build branch/sc-t1, not release/v0.2.0

After build gttc, please rename gttc to gttc-t1, to avoid the confuse.

Create new address for side chain miner, if you got more than one super node , please make sure to build a new address for each one. The miner address can be build on TTC connect or follow command
```shell
./gttc-t1 --datadir your_side_chain_node_dir/ account new
```
#### Notice 
All address or hash value is just for sample!

# Step 1 : Setup Coinbase for Sidechain

Each supernode should assign an address as miner to delegate this supernode to mine on t1 side chain. This action can be done by custom transaction which sign by this supernode.

#### Transaction sample:
```shell
> eth.sendTransaction({from:eth.accounts[0],to:"76378fc59f3c5a69ee5ba6c23d525ae9f8421992",value:web3.toWei(10),data:web3.toHex("ufo:1:sc:setcb:0x3210000000000000000000000000000000000000000000000000000000000000:")})
```
#### Data description:
```shell
// supernode address, which unlock in console 
from: eth.accounts[0]

// sidechain miner address to delegate this supernode(replace this address by yours)
to: 76378fc59f3c5a69ee5ba6c23d525ae9f8421992 

// initialize fee for setup the side chain coinbase. please keep this in the address miner address, do not whithdraw until you change the side chain miner for this side chain
value: web3.toWei(10) 

// hash name of t1 side chain
data: web3.toHex("ufo:1:sc:setcb:0x3210000000000000000000000000000000000000000000000000000000000000:")  
```

#### Notice:

1. The balance of sidechain miner address on t1 side chain will always be zero, so do not use this address do any other tx on side chain.
2. The sidechain miner address will also used to send confirm transaction about side chain, so if you want to withdraw the miner reward from these address on mainnet, please left at least 10 ttc for system custom transaction.


# Step 2 : Start running side chain

#### Command sample
```shell
./gttc-t1 --datadir your_side_chain_node_dir/ --port 30312 --sca -unlock '5320d9e372c2d51cf1f166384142ace1198e32a2' --password pass.txt  --mine
```

#### Arguments description
```shell
--datadir  // the directory of your node
--port     // listen port of your node
--sca      // this node is belong to side chain
--unlock   // side chain miner account
--password // password for this keystore
--mine     // mine
```

The gttc-t1 also support set the mainnet rpc address for running sidechain, more argument 
```shell
--sca.mainrpcaddr // Address of main chain
--sca.mainrpcport //  Port of main chain rpc port (default: 0)
```

# Step 3 : Make Sidechain accept by Mainnet

# Step 4 : Charge tgas for Sidechain

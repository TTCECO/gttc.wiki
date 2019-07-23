**DISCLAIMER:**  TTC Foundation makes its contribution on a voluntary basis as a member of the TTC community and is not responsible for ensuring the overall performance of the software or any related applications. We make no representation, warranty, guarantee or undertaking in respect of the software or any related documentation, whether expressed or implied, including but not limited to the warranties or merchantability, fitness for a particular purpose and noninfringement. In no event shall we be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or documentation or the use or other dealings in the software or documentation. Any test results or performance figures are indicative and will not reflect performance under all conditions. Any reference to any third party or third-party product, service or other resource is not an endorsement or recommendation by TTC Foundation We are not responsible, and disclaim any and all responsibility and liability, for your use of or reliance on any of these resources. Third-party resources may be updated, changed or terminated at any time, so the information here may be out of date or inaccurate.


# All Address/Hash in this document is sample, do not use!

# Step 0 : Ready for Sidechain

Download and build gttc from branch/sc-t1, which is the gttc version for this t1 side chain. More information about build gttc, please follow the instructions on [Building GTTC](https://github.com/TTCECO/gttc/wiki/Building-GTTC), just make sure to build branch/sc-t1, not release/v0.2.0

After build gttc, please rename gttc to gttc-t1, to avoid the confuse.

Create new address for side chain miner, if you got more than one super node , please make sure to build a new address for each one. The miner address can be build on TTC connect or follow command
```shell
./gttc-t1 --datadir your_side_chain_node_dir/ account new
```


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
./gttc-t1 --datadir your_side_chain_node_dir/ --port 30312 --sca --sca.mainrpcaddr "10.0.142.0" --sca.mainrpcport 8503 -unlock '5320d9e372c2d51cf1f166384142ace1198e32a2' --password pass.txt  --mine
```

#### Arguments description
```shell
--datadir  // the directory of your node
--port     // listen port of your node
--sca      // this node is belong to side chain
--unlock   // side chain miner account
--password // password for this keystore
--mine     // mine
--sca.mainrpcaddr //  Address of main chain rpc node 
--sca.mainrpcport //  Port of main chain rpc node 
```

If your node of side chain running correct, the log information will like below

```shell
INFO [07-22|09:24:05] Maximum peer count                       ETH=25 LES=0 total=25
INFO [07-22|09:24:05] Starting peer-to-peer node               instance=gttc/v0.2.0-sidechain-stable/linux-amd64/go1.11.5
INFO [07-22|09:24:05] Allocated cache and file handles         database=/home/peng/scnet/node1/gttc/chaindata cache=768 handles=512
INFO [07-22|09:24:05] Writing default main-net genesis block
INFO [07-22|09:24:05] Persisted trie from memory database      nodes=0 size=0.00B time=3.422µs gcnodes=0 gcsize=0.00B gctime=0s livenodes=1 livesize=0.00B
INFO [07-22|09:24:05] Initialised chain configuration          config="{ChainID: 8123 Homestead: 1 EIP150: 2 EIP155: 3 EIP158: 3 Byzantium: 4 Constantinople: <nil> Engine: alien}"
INFO [07-22|09:24:05] Initialised alien configuration          config="{Period:1 Epoch:201600 MaxSignerCount:21 MinVoterBalance:+100000000000000000000 GenesisTimestamp:1554004800 SelfVoteSigners:[] SideChain:false MCRPCClient:<nil> PBFTEnable:false TrantorBlock:+5 TerminusBlock:<nil> LightConfig:<nil>}"
INFO [07-22|09:24:05] Maximum peer count                       ETH=25 LES=0 total=25
INFO [07-22|09:24:05] Starting peer-to-peer node               instance=gttc/v0.2.0-sidechain-stable/linux-amd64/go1.11.5
INFO [07-22|09:24:05] Allocated cache and file handles         database=/home/peng/scnet/node1/gttc/chaindata cache=768 handles=512
INFO [07-22|09:24:05] Writing default main-net genesis block
INFO [07-22|09:24:05] Persisted trie from memory database      nodes=0 size=0.00B time=3.422µs gcnodes=0 gcsize=0.00B gctime=0s livenodes=1 livesize=0.00B
INFO [07-22|09:24:05] Initialised chain configuration          config="{ChainID: 8123 Homestead: 1 EIP150: 2 EIP155: 3 EIP158: 3 Byzantium: 4 Constantinople: <nil> Engine: alien}"
INFO [07-22|09:24:05] Initialised alien configuration          config="{Period:1 Epoch:201600 MaxSignerCount:21 MinVoterBalance:+100000000000000000000 GenesisTimestamp:1554004800 SelfVoteSigners:[] SideChain:false MCRPCClient:<nil> PBFTEnable:false TrantorBlock:+5 TerminusBlock:<nil> LightConfig:<nil>}"
INFO [07-22|09:24:05] Initialising TTC protocol                versions="[63 62]" network=8123
INFO [07-22|09:24:05] Loaded most recent local header          number=0 hash=aed8dd…a45a9d td=1
INFO [07-22|09:24:05] Loaded most recent local full block      number=0 hash=aed8dd…a45a9d td=1
INFO [07-22|09:24:05] Loaded most recent local fast block      number=0 hash=aed8dd…a45a9d td=1
INFO [07-22|09:24:05] Regenerated local transaction journal    transactions=0 accounts=0
INFO [07-22|09:24:05] Starting P2P networking
INFO [07-22|09:24:07] UDP listener up                          self=enode://61f22feba7bd39147630431a0001e4348d86c6cf78814901695d00f37601e66ab4e0c01d3eee21dc5b3619639d84a117d59bf6231bd8632cda7d3ee0e3452beb@[::]:30311
INFO [07-22|09:24:07] RLPx listener up                         self=enode://61f22feba7bd39147630431a0001e4348d86c6cf78814901695d00f37601e66ab4e0c01d3eee21dc5b3619639d84a117d59bf6231bd8632cda7d3ee0e3452beb@[::]:30311
INFO [07-22|09:24:07] IPC endpoint opened                      url=/home/peng/scnet/node1/gttc.ipc
INFO [07-22|09:24:07] HTTP endpoint opened                     url=http://localhost:8501           cors= vhosts=localhost
INFO [07-22|09:24:09] Unlocked account                         address=t1e52eA7b1841D3B98775599e8eA28b3Af2C4b72CD
INFO [07-22|09:24:09] Transaction pool price threshold updated price=500000000000
INFO [07-22|09:24:09] Etherbase automatically configured       address=t1e52eA7b1841D3B98775599e8eA28b3Af2C4b72CD
INFO [07-22|09:24:09] Starting mining operation
INFO [07-22|09:24:09] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=185.995µs
INFO [07-22|09:24:09] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=215.742µs
WARN [07-22|09:24:09] Block sealing failed                     err=unauthorized
INFO [07-22|09:24:10] Commit new mining work                   number=1 txs=0 uncles=0 elapsed=186.401µs

```
#### Notice
1. Till now, the side chain will start to seal block. When the supernode of Mainnet have right to seal one block , the side chain miner which delegate that mainnet supernode also have right to seal blocks.
2. The block height show here is the block height of this side chain , not the mainnet block height.
3. About the mainnet rpc node address, it recommend to use your own rpc node. but all supernodes still can connect us, we will provide different address for each of supernodes. 

# Step 3 : Make Sidechain accept by Mainnet

This process need proposal & declare. We will proposal to add this side chain by the transaction as follow, and pay the proposal deposit .

#### Proposal transaction sample
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:proposal:proposal_type:4:sccount:3:screward:10:schash:0x3210000000000000000000000000000000000000000000000000000000000000:vlcnt:10")})
```

#### Data description:
```shell
// type 4 means this is an add side chain proposal
proposal_type:4

// the block number miner should seal in each mainnet period
sccount:3

// 10 means the miner reward for this side chain is 10/1000 of mainnet 
screward:10

// hash name of side chain 
schash:0x3210000000000000000000000000000000000000000000000000000000000000

// the loop length of this proposal before conclusion.
// this number will be large in real mainnet
vlcnt:10
```
 
The transaction hash of this proposal transaction will be use for declare transaction which need send by all the super nodes owner. only if the confirm declare on this proposal more than 2/3, this proposal will be success. (2/3 is the stake supernodes delegate, not the number of supernodes )

#### Declare transaction sample
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0:decision:yes")})
```

#### Data description:
```shell
// hash value of the proposal transaction
hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0

// the confirm about this proposal (not declare equal to decision:no)
decision:yes
```

#### Notice:
The hash show here is just the sample! please do not use them.

# Step 4 : Charge tgas for Sidechain

When the side chain start running, there is no money on side chain, and the miner of side chain not get tgas on side chain (the side chain miner will get ttc on mainnet), so if any app want to use side chain, they need to charge tgas on sidechain.

#### Charging tgas transaction sample
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:proposal:proposal_type:8:scrt:0x74883A82Eb05c1EFfF9C40F6101b7D8E7DE52504:scrf:15000:scrr:100:scrl:1000000:schash:0x4210000000000000000000000000000000000000000000000000000000000000:vlcnt:10")})
```

#### Data description:
```shell
// 8 mean this is a charge tgas proposal
proposal_type:8

// target address on t1 side chain
scrt:0x74883A82Eb05c1EFfF9C40F6101b7D8E7DE52504

// charge amount of ttc
scrf:15000

// the tgas/ttc rate, 100means chage 1 ttc ,you will get 100 tgas on t1 sidechain
scrr:100

// the length which side chain miners will get all of the charge fee about this charge proposal
scrl:1000000

// hash name of side chain
schash:0x4210000000000000000000000000000000000000000000000000000000000000

// the loop length of this proposal before conclusion.
vlcnt:10
```

#### Declare sample
```shell
eth.sendTransaction({from:eth.accounts[0],to:eth.accounts[0],value:0,data:web3.toHex("ufo:1:event:declare:hash:t019936d32dd513ecfca27d616aac04e3ed5dff48d5f4118eb57c63d8ff8ccb3b0:decision:yes")})
```
The declare process is same as last step.
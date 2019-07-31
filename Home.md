* For the API reference and developer documentation head over to the auto generated [GoDoc](https://godoc.org/github.com/TTCECO/gttc) documentation.
* GTTC is base on go-ethereum code, so if you find `geth` in this wiki, replace it with `gttc` and try again ;-)

This is the Wiki for the official Go implementation of TTC, A Decentralized and Incentivized Social Networking Protocol.For generic TTC-related information see our website: [https://www.ttc.eco/](https://www.ttc.eco). 

#### About gttc

gttc is base on [go-ethereum](https://github.com/ethereum/go-ethereum), the main part be modified is in [consensus](https://github.com/TTCECO/gttc/consensus/) directory. We add a new consensus algorithm named [alien](https://github.com/TTCECO/gttc/consensus/alien/) in it.

Alien is a simple version of DPOS-PBFT consensus algorithm, which in [consensus/alien](https://github.com/TTCECO/gttc/consensus/alien/) and you can find reference about alien on [godoc](https://godoc.org/github.com/TTCECO/gttc/consensus/alien):

* **alien.go**          : Implement the consensus interface
* **custom_tx.go**      : Process the custom transaction such as vote,proposal,declare and so on...
* **snapshot.go**       : Keep the snapshot of vote and confirm status for each block
* **signer_queue.go**   : calculate the order of signer queue
* **api.go**            : API
* **cross_chain.go**    : Cross chain communication by custom transaction

We use header.extra to record the all information of current block and keep signature of miner. The snapshot keep vote & confirm information of whole chain, which will be update by each Seal or VerifySeal. By the end of each loop, the miner will calculate the next loop miners from the snapshot. Code annotation will show the details about how it works.

#### Minimum requirements

Requirement|Notes
---|---
Go version | Go1.9 or higher

Main entry points:

* [Installation Instructions](https://github.com/TTCECO/gttc/wiki/Building-GTTC)
* [Developer/Management API](https://github.com/TTCECO/gttc/wiki/Management-APIs)
* [Managing Accounts](https://github.com/TTCECO/gttc/wiki/Managing-your-accounts)
* [Command Line Options](https://github.com/TTCECO/gttc/wiki/Command-Line-Options)
* [JavaScript Console](https://github.com/TTCECO/gttc/wiki/JavaScript-Console)
* [Private Network](https://github.com/TTCECO/gttc/wiki/HOWTO_RUNNING_TEST_ON_PRIVATE_NETWORK)
* [Developers' Guide](https://github.com/TTCECO/gttc/wiki/)
* [Enode list for Mainnet & Slavenet](https://github.com/TTCECO/gttc/wiki/Public-Enode-address)

* [build slave network instruction](https://github.com/TTCECO/gttc/wiki/build-slave-network-instruction)
* [how to check running status of slave network](https://github.com/TTCECO/gttc/wiki/how-to-check-running-status-of-slave-network)

Sidebar lists all pages.

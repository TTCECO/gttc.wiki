## Building from source

#### Install Golang
Install latest distribution of Go (v1.11) if you don't have it already:

[See instructions](https://github.com/TTCECO/gttc/wiki/Installing-Go#ubuntu-1404)

Building `gttc` requires Go and C compilers to be installed:

```shell
sudo apt-get install -y build-essential golang
```

#### Download & Build

Download gttc code by go get

```shell
go get github.com/TTCECO/gttc
```
gttc will be found in **$GOPATH/src/github.com/TTCECO/gttc** on your server.

Or you can clone the gttc project from github and move the gttc into **$GOPATH/src/github.com/TTCECO/**
```shell
git clone https://github.com/TTCECO/gttc.git
```

Check out the last release version

```shell
cd $GOPATH/src/github.com/TTCECO/gttc
git checkout release/v0.2.0

```

Finally, build the `gttc` program using the following command.
```shell
make gttc
```
You can now run `build/bin/gttc` to start your node and connect to our **Mainnet**.

`build/bin/gttc --testnet` is used to connect our **Testnet**.


If you want to try as supernode on Testnet, please follow the [Try as Supernode on Testnet](https://github.com/TTCECO/gttc/wiki/TRY-AS-SUPERNODE-ON-TESTNET)

## Building from source

### Building Gttc (command line client)

Clone the repository to a directory of your choosing:

```shell
git clone https://github.com/TTCECO/gttc
```
Install latest distribution of Go (v1.7) if you don't have it already:

[See instructions](https://github.com/TTCECO/gttc/wiki/Installing-Go#ubuntu-1404)

Building `gttc` requires Go and C compilers to be installed:

```shell
sudo apt-get install -y build-essential golang
```

Finally, build the `gttc` program using the following command.
```shell
cd gttc/cmd/gttc
go build
```

You can copy gttc to your path and run `./gttc --testnet` to start your node and connect to our testnet.

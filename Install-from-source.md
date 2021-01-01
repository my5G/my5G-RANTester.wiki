## Recommended environment

* CPU type: x86-64 (specific model and number of cores only affect performance)
* RAM: 1 GB
* Operating System (OS): Linux Ubuntu 18.04 or 20.04 LTS.

The installation can be done directly in the host OS or inside a virtual machine (VM).

## Requirements

Install GCC:
```
sudo apt update && sudo apt -y install build-essential
```

Install GSL:
```
sudo apt -y install libgsl-dev
```

Install Go (assuming there is no previous version installed):
```
wget https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
sudo tar -C /usr/local -zxvf go1.14.4.linux-amd64.tar.gz
mkdir -p ~/go/{bin,pkg,src}
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export GOROOT=/usr/local/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin:$GOROOT/bin' >> ~/.bashrc
source ~/.bashrc
```

## RAN Tester

Download the source code:
```
git clone https://github.com/my5G/my5G-RANTester.git
```

Install the dependencies:
```
cd my5G-RANTester
go mod download
```
  
Build the binary:
```
cd cmd 
go build app.go
```

Edit configuration file **config/config.yml** and make the following procedures.

1. Configure **amfif** with the AMF IP address, port and core name that you are testing. Currently, there are three options for **name**: my5g-core, free5gc or open5gs. For example:
```yaml
amfif:
  ip: "127.0.0.1"
  port: 38412
  name: "free5gc"
```

2. Change **upif** with UPF IP address and port (N3 reference point). For example:
```yaml
upfif:
  ip: "10.200.200.102"
  port: 2152
```

3. Check the values in UE (key,opc,amf), as illustrated below. The same values must be registered in the 5G core under evaluation since they are used by the my5G-RANTester during the tests. For example:
```yaml
  key: "70d49a71dd1a2b806a25abe0ef749f1e"
  opc: "6f1bf53d624b3a43af6592854e2444c7"
  amf: "8000"
```

Done! The software is successfully installed.
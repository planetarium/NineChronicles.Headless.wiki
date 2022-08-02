# Goal
This document guides you to create your own local blockchain with headless node from scratch.  
You also can attach to existing NineChronicles blockchain as one of Nodes.  
We hope you can easily start participating and/or contributing NineChronicles from here.

# Instructions
## 1. Environment
- Windows 10 or 11 is recommended
- Linux/macOS also works, but the compatibility is not guaranteed.
    - Also support apple silicon.
## 2. Requirements
- .NET SDK
    - .NET 6.0
    - .NET core 3.1

## 3. Prepare repository
```shell
git clone https://github.com/planetarium/NineChronicles.Headless -- recursive
cd NineChronicles.Headless
git checkout main  # If you're contributor, skip thi step
git pull
git submodule update --recursive
```

## 4. Build and run headless

### 4.1. Attach to existing blockchain network as one of node.  
We're going to use mainnet config that is same as the released game client uses.  
You will attach to NineChronicles mainnet with this instruction.  

---

> #### **WARNING**
> You have to download blockchain snapshot to run mainnet node.  
> This will consume over 30GB of your computer.  
> If you do not have enough disk space, please do not try this.  

---

1. Get configurations to connect
```shell
curl https://download.nine-chronicles.com/9c-launcher-config.json -o dist/config.json
```
2. Download blockchain snapshot
Download latest snapshot from [HERE](https://snapshots.nine-chronicles.com/main/partition/full/9c-main-snapshot.zip).
Extract zip file to suitable place to persist blockchain data.
The path will be used to run headless node.

3. Build and run
```shell
dotnet run --project .\NineChronicles.Headless.Executable\
  --V=[App Protocol version]
  --G=https://download.nine-chronicles.com/genesis-block-9c-main  # Genesis block of NineChronicles mainnet
  --store-type=rocksdb
  --store-path=[Absolute path of snapshot data]
  -I=turn://0ed3e48007413e7c2e638f13ddd75ad272c6c507e081bd76a75e4b7adc86c9af:0apejou+ycZFfwtREeXFKdfLj2gCclKzz5ZJ49Cmy6I=@turn-us.planetarium.dev:3478
  -I=turn://0ed3e48007413e7c2e638f13ddd75ad272c6c507e081bd76a75e4b7adc86c9af:0apejou+ycZFfwtREeXFKdfLj2gCclKzz5ZJ49Cmy6I=@turn-us2.planetarium.dev:3478
  -I=turn://0ed3e48007413e7c2e638f13ddd75ad272c6c507e081bd76a75e4b7adc86c9af:0apejou+ycZFfwtREeXFKdfLj2gCclKzz5ZJ49Cmy6I=@turn-us3.planetarium.dev:3478
  -I=turn://0ed3e48007413e7c2e638f13ddd75ad272c6c507e081bd76a75e4b7adc86c9af:0apejou+ycZFfwtREeXFKdfLj2gCclKzz5ZJ49Cmy6I=@turn-us4.planetarium.dev:3478
  -I=turn://0ed3e48007413e7c2e638f13ddd75ad272c6c507e081bd76a75e4b7adc86c9af:0apejou+ycZFfwtREeXFKdfLj2gCclKzz5ZJ49Cmy6I=@turn-us5.planetarium.dev:3478
  --peer=027bd36895d68681290e570692ad3736750ceaab37be402442ffb203967f98f7b6,9c-main-tcp-seed-1.planetarium.dev,31234
  --peer=02f164e3139e53eef2c17e52d99d343b8cbdb09eeed88af46c352b1c8be6329d71,9c-main-tcp-seed-2.planetarium.dev,31234
  --peer=0247e289aa332260b99dfd50e578f779df9e6702d67e50848bb68f3e0737d9b9a5,9c-main-tcp-seed-3.planetarium.dev,31234
  --no-miner
  --workers=1000
```
You can get all the options in `README.md`.

### 4.2. Create your own isolated blockchain.

1. Create new genesis block
```shell
## WIP
```

2. Create private key for block miner
```shell
dotnet tool install -g Libplanet.Tools
planet key generate
[... New private key ...]
```
Please save generated private key. It'll be used to mine blocks of your own chain.

3. Build and run
**Do not use your own option and mainnet option.**
```shell
dotnet run --project .\NineChronicles.Headless.Executable\ 
  -V=[App Protocol Version] 
  -G=[Absolute path of your genesis] 
  --store-type=memory 
  --workers=1000 
  --host=localhost 
  --port=[port number to use] 
  --miner-private-key=[Your miner's private key]
```
Because we use `memory` as store type, everytime you run this program will reset and mine block from `#1` again.  
If you want persist your own blockchain, change `--store-type` option to `rocksdb` instead `memory`.

# Troubleshooting
1. I cannot install .NET Core 3.1 on my machine
    - If you're running ubuntu 22.04 LTS or later, you cannot install .NET Core 3.1.
    - To resolve this, you should download .NET 3.1 tarball and merge it with .NET 6.0 folder.
    - You can get some help in [this page](https://www.notion.so/planetarium/9c-53b1ca825a5f443f96521b171eac7b5c#1651f0dbb56d4d4db3cf34b0d445b12d) (Korean)

# References
- [README](https://github.com/planetarium/NineChronicles.Headless/blob/main/README.md)
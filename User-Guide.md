## User Guide - Running Snowblossom

There are two methods:

* Run packaged jars `java -jar <MODULE>_deploy.jar <config>`
* Run source built  `bazel-bin/<MODULE> <config>`

Config files are explained [here](https://github.com/snowblossomcoin/snowblossom/wiki/7.-Configs)


### Node (SnowBlossomNode)


```
bazel-bin/SnowBlossomNode node.conf
java -jar SnowBlossomNode_deploy.jar node.conf
```

### Client
Requires: Node

```
bazel-bin/SnowBlossomClient client.conf`
bazel-bin/SnowBlossomClient client.conf send <amount> <address>

java -jar SnowBlossomClient_deploy.jar client.conf
java -jar SnowblossomClient_deploy.jar client.conf send <amount> <address>
```

### Miner
Requires: Node, Local Snowfield in `snow/`

```
bazel-bin/SnowBlossomMiner miner.conf
java -jar SnowBlossomMiner_deploy.jar miner.conf
```

### PoolMiner
Requires: Pool(MrPlow)

The current snowfield MUST be made present in `snow/`
```
bazel-bin/PoolMiner pool-miner.conf
java -jar PoolMiner_deploy.jar pool-miner.conf
```

### Pool (MrPlow)
Requires: Node

```
bazel-bin/MrPlow pool.conf
java -jar MrPlow_deploy.jar pool.conf
```

### Explorer (Shackleton)
Requires: Node

```
bazel-bin/Shackleton explorer.conf
java -jar Shackleton_deploy.jar explorer.conf
```
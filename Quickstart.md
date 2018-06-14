# Windows

1. [Install Java 1.8+](https://java.com/en/download/)
2. Download the latest release
    * [Snowblossom.org](https://snowblossom.org/releases/windows/index.html)
    * OR
    * [Github](https://github.com/snowblossomcoin/snowblossom/releases)
3. unzip
4. Run **node.bat**
    * Allow the node to download the blockchain and sync
    * **Note**: Windows sometimes requires you set `db_type=lobstack` in the node.conf [ISSUE](https://github.com/snowblossomcoin/snowblossom/issues/32)
5. Run **client.bat**

MINING

6. [Download the current snowfield to the **snow** directory](https://snowblossom.org/snowfields/index.html)
    * Example: **snow/snowblossom.N**
    * You must maintain **the** current snowfield as difficulty increases.
7. Run **miner.bat**, **miner-mem.bat**, or **miner-pool.bat**
8. [Review the User Guide](https://github.com/snowblossomcoin/snowblossom/wiki/7.-User-Guide)

***

# ~~Linux~~ (future)

1. Install OpenJDK 8+ `sudo apt-get install openjdk-8-jdk`
2. [Download the latest release](https://github.com/snowblossomcoin/snowblossom/releases)
3. unzip
4. ~~Run **node.sh**~~ (future)
5. ~~Run **client.sh**~~ (future)

MINING

6. [Download the current snowfield to the **snow** directory](https://snowblossom.org/snowfields/index.html)
    * Example: **snow/snowblossom.N**
    * You must maintain **the** current snowfield as difficulty increases.
7. ~~Run **miner.sh**~~ (future)
8. [Review the User Guide](https://github.com/snowblossomcoin/snowblossom/wiki/7.-User-Guide)
## Install from Source (all platforms)

1. Install Java 8+
   * **Windows**: [Java](https://java.com/en/download/) **64 BIT**
   * **Linux** OpenJDK 8+ `apt-get install openjdk-8-jdk`
2. [Install Bazel](https://docs.bazel.build/versions/master/install.html)
3. Download source code:
   * `git clone https://github.com/snowblossomcoin/snowblossom`
   * OR
   * [Download the latest **source code** zip](https://github.com/snowblossomcoin/snowblossom/releases)
4. Inside source directory run `bazel build :all`
5. Run the Node `bazel-bin/SnowBlossomNode node.conf`
    * Allow the the node to download the blockchain and sync
6. Run the Client `bazel-bin/SnowBlossomClient client.conf`
5. (optional) Build **Stand Alone Jar** Files
```
bazel build \
:SnowBlossomMiner_deploy.jar \
:SnowBlossomNode_deploy.jar \
:SnowBlossomClient_deploy.jar \
:Shackleton_deploy.jar
```


## Testing
```
bazel test :all
```


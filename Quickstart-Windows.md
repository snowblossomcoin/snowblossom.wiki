## Install Java

[Java SE JRE Download](http://www.oracle.com/technetwork/java/javase/downloads/index.html)


## Download Self-contained Zip file

[Windows Releases](https://snowblossom.org/releases/windows/index.html)

Extract that file.

## Download snowfield torrent files - only needed for mining

You can let the miner binary build these automatically, but it does take some time so you may prefer to download them.
https://snowblossom.org/snowfields/index.html

If you look on the [Explorer](https://explorer.snowblossom.org/) you can see which field is currently active.

Put the resulting files in the "snow" directory created by extracting the zip file above.

## Start Node

* Run node.bat  
* That will start up a terminal window, leave that running.

### Sometimes there are problems

If you see Exception in thread "main" java.lang.UnsatisfiedLinkError, you are hitting a rocks db problem:

https://github.com/snowblossomcoin/snowblossom/issues/32

The workaround is to open node.conf, and set:
```db_type=lobstack```

This will use a key-value store called lobstack that I created.  It is pure java so we avoid strange DLL/JNI issues.

https://github.com/fireduck64/duckutil/tree/master/src/lobstack

## Start Client

* Run client.bat
* That will generate some addresses and display your balance.  You can leave that running or close it.

## Start Miner

* Run miner.bat
* This will use your local node for information to mine.  When it is working properly it will display a hash rate
that looks like:
  ** INFO: Mining rate: 46110.5/sec
* When it finds a block, the client display should soon update with the block value.

Note: if you are generating the snow fields rather than downloading them, that can take a while.  Be patient.

### To run in ram

* Run miner-mem.bat.  You made need to edit miner-mem.bat to have enough ram for the current snow field plus some overhead.

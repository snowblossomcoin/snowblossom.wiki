

## Config Files

  * Each component uses a config file - [[Example Configs|Config Files]]
  * By default, they're located in `configs/`

---

## Node

Nodes store the blockchain and work with clients and miners.

* Your node should always be running
* Everything else relies on your node
* You can configure 1 node, and modify your configs to connect there.

---

## Client

Manage your wallet, addresses and keys.  **BACK UP YOUR WALLET**


#### Sending

Open a terminal, or run **cmd-here.bat** and type:
  * Windows: `client.bat send <amount> <snow:address>`
  * Linux:   `client.sh send <amount> <snow:address>`

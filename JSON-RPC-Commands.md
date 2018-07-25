# SnowBlossomClient

Turn on rpcserver by running the client with the command 'rpcserver'.  This is done to make sure that running the client (with full access to the wallet in question) is intentional.  Requires the following config settings, rpc_port, rpc_username, rpc_password.

## getfresh

Gets a fresh address.  Optional parameters:
* mark_used -  (default: false) if true, mark this address as used so it will not be used as change or returned by other getfresh calls.
* generate_now -  (default: false) rather than using the unused key pool, generate a new address to use

```
curl -d '{ "jsonrpc": "2.0", "method":"getfresh", "id":"getfresh", "params": { "mark_used": true, "generate_now": true }}' http://cows:two@localhost:11323/
```
```
{
  "result": {
    "address": "snowtest:fxuc95w50hkpxjrkhmk3zffxdh3qsd5jkh7v8pq7",
    "mark_used": true,
    "generate_now": true
  },
  "id": "getfresh",
  "jsonrpc": "2.0"
}
```

## getbalance

Get the wallet balance in both SNOW (double) and flakes.

```
curl -d '{ "jsonrpc": "2.0", "method":"balance", "id":"balance"}' http://cows:two@localhost:11323/
```
```
{
  "result": {
    "unconfirmed": 0,
    "spendable": 376960.914462,
    "flake_confirmed": 376960914462,
    "flake_spendable": 376960914462,
    "confirmed": 376960.914462,
    "flake_unconfirmed": 0
  },
  "id": "balance",
  "jsonrpc": "2.0"
}
```

## send

Send snow.
* broadcast - (default: true) broadcast transaction on network
* to - map of addresses to values to send snow to
* fee - fee to use, if not set use default recommended fee

```
curl -d '{ "jsonrpc": "2.0", "method":"send", "id":"send_test", "params": { "broadcast": true, "to": {"snowtest:j4hl7axx24yy9m3pfmag3a3jn26f20rwz3u9jhr9": 25.0, "snowtest:u4wmy9c8n56vd9285srvd4928ewm0urru2g7va2m": 50.0 }}}' http://cows:two@localhost:11323/
```
```
{
  "result": {
    "tx_data": "0a2076778ef524431be2ff1bd5f64c87b87ae23f7365c8f3bd63fdc976a81096fe5412c1010801223a0a1421fa02f21054e2eb3e2cf98b6029670acbce24371220d716e41541cd8dbc10087b59dc0d29f3694f1eb9f543dc2d8f3189fe009aaf5718022a1c08a489f2ed4812140f4d22d81353034d728535c8ca113dff3722f7a82a1b08c0f0f50b1214956fff74c6554842ee214efa88f6329ab4953c6e2a1b0880e1eb171214e55db217079d34c69547a406c6d4aa3e5db7f063322908011225080112210210199c6716562c00b0797d20c45169e813f83e88c91de12c1f830ed591f86f7c1a4a1a483046022100aef2bbd91245f3f34064f8a4e5d44596aaab72e060f039f227781cf09edc41f60221009cd209d0e961dad2866e692bf2fe5ea46ae9b672a74bb714432eb4c5b6c283be",
    "tx_hash": "76778ef524431be2ff1bd5f64c87b87ae23f7365c8f3bd63fdc976a81096fe54"
  },
  "id": "send_test",
  "jsonrpc": "2.0"
}
```

# MrPlow
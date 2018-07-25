# SnowBlossomClient

Turn on rpcserver by running the client with the command 'rpcserver'.  This is done to make sure that running the client (with full access to the wallet in question) is intentional.  Requires the following config settings, rpc_port, rpc_username, rpc_password.

## getfresh

Gets a fresh address.  Optional parameters:
* mark_used - if true, mark this address as used so it will not be used as change or returned by other getfresh calls.
* generate_now - rather than using the unused key pool, generate a new address to use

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

# MrPlow
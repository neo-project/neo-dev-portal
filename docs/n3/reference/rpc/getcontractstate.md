# getcontractstate Method

Queries the contract information with the contract script hash or native contract name. 

:::note
You must install the plugin [RpcServer](https://github.com/neo-project/neo-modules/releases) before you can invoke the method.
:::

## Parameter Description

- script_hash / contract_id / native_contract_name: Contract script hash or Contract ID or the native contract name.

  Such as: `-5`, `0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5`, `neotoken`.

  If you want to look up the name or ID of a native contract, you can use the [getnativecontracts](getnativecontracts.md) method.

  | Native Contract Name | ID   | ScriptHash                                 |
  | -------------------- | ---- | ------------------------------------------ |
  | ContractManagement   | -1   | 0xfffdc93764dbaddd97c48f252a53ea4643faa3fd |
  | StdLib               | -2   | 0xacce6fd80d44e1796aa0c2c625e9e4e0ce39efc0 |
  | CryptoLib            | -3   | 0x726cb6e0cd8628a1350a611384688911ab75f51b |
  | LedgerContract       | -4   | 0xda65b600f7124ce6c79950c1772a36403104f2be |
  | NeoToken             | -5   | 0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5 |
  | GasToken             | -6   | 0xd2a4cff31913016155e38e474a2c06d08be276cf |
  | PolicyContract       | -7   | 0xcc5e4edd9f5f8dba8bb65734541df7a1c081c67b |
  | RoleManagement       | -8   | 0x49cf4e5378ffcd4dec034fd98a174c5491e395e2 |
  | OracleContract       | -9   | 0xfe924b7cfe89ddd271abaf7210a80a7e11178758 |

## Exception

- -102, Unknown contract.

## Example

Request body:

```json
{
  "jsonrpc": "2.0",
  "method": "getcontractstate",
  "params": ["neotoken"],
  "id": 1
}
```

or

```json
{
  "jsonrpc": "2.0",
  "method": "getcontractstate",
  "params": ["0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5"],
  "id": 1
}
```

Response body (NeoToken on Neo N3 MainNet, recorded on December 28, 2026):

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "id": -5,
        "hash": "0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5",
        "nef": {
            "magic": 860243278,
            "compiler": "neo-core-v3.0",
            "source": "",
            "tokens": [],
            "script": "EEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dAEEEa93tnQBBBGvd7Z0AQQRr3e2dA",
            "checksum": 1991619121
        },
        "manifest": {
            "name": "NeoToken",
            "abi": {
                "methods": [
                    {
                        "name": "balanceOf",
                        "offset": 0,
                        "parameters": [
                            {
                                "name": "account",
                                "type": "Hash160"
                            }
                        ],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "decimals",
                        "offset": 7,
                        "parameters": [],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "getAccountState",
                        "offset": 14,
                        "parameters": [
                            {
                                "name": "account",
                                "type": "Hash160"
                            }
                        ],
                        "returntype": "Array",
                        "safe": true
                    },
                    {
                        "name": "getAllCandidates",
                        "offset": 21,
                        "parameters": [],
                        "returntype": "InteropInterface",
                        "safe": true
                    },
                    {
                        "name": "getCandidateVote",
                        "offset": 28,
                        "parameters": [
                            {
                                "name": "pubKey",
                                "type": "PublicKey"
                            }
                        ],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "getCandidates",
                        "offset": 35,
                        "parameters": [],
                        "returntype": "Array",
                        "safe": true
                    },
                    {
                        "name": "getCommittee",
                        "offset": 42,
                        "parameters": [],
                        "returntype": "Array",
                        "safe": true
                    },
                    {
                        "name": "getCommitteeAddress",
                        "offset": 49,
                        "parameters": [],
                        "returntype": "Hash160",
                        "safe": true
                    },
                    {
                        "name": "getGasPerBlock",
                        "offset": 56,
                        "parameters": [],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "getNextBlockValidators",
                        "offset": 63,
                        "parameters": [],
                        "returntype": "Array",
                        "safe": true
                    },
                    {
                        "name": "getRegisterPrice",
                        "offset": 70,
                        "parameters": [],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "onNEP17Payment",
                        "offset": 77,
                        "parameters": [
                            {
                                "name": "from",
                                "type": "Hash160"
                            },
                            {
                                "name": "amount",
                                "type": "Integer"
                            },
                            {
                                "name": "data",
                                "type": "Any"
                            }
                        ],
                        "returntype": "Void",
                        "safe": false
                    },
                    {
                        "name": "registerCandidate",
                        "offset": 84,
                        "parameters": [
                            {
                                "name": "pubkey",
                                "type": "PublicKey"
                            }
                        ],
                        "returntype": "Boolean",
                        "safe": false
                    },
                    {
                        "name": "setGasPerBlock",
                        "offset": 91,
                        "parameters": [
                            {
                                "name": "gasPerBlock",
                                "type": "Integer"
                            }
                        ],
                        "returntype": "Void",
                        "safe": false
                    },
                    {
                        "name": "setRegisterPrice",
                        "offset": 98,
                        "parameters": [
                            {
                                "name": "registerPrice",
                                "type": "Integer"
                            }
                        ],
                        "returntype": "Void",
                        "safe": false
                    },
                    {
                        "name": "symbol",
                        "offset": 105,
                        "parameters": [],
                        "returntype": "String",
                        "safe": true
                    },
                    {
                        "name": "totalSupply",
                        "offset": 112,
                        "parameters": [],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "transfer",
                        "offset": 119,
                        "parameters": [
                            {
                                "name": "from",
                                "type": "Hash160"
                            },
                            {
                                "name": "to",
                                "type": "Hash160"
                            },
                            {
                                "name": "amount",
                                "type": "Integer"
                            },
                            {
                                "name": "data",
                                "type": "Any"
                            }
                        ],
                        "returntype": "Boolean",
                        "safe": false
                    },
                    {
                        "name": "unclaimedGas",
                        "offset": 126,
                        "parameters": [
                            {
                                "name": "account",
                                "type": "Hash160"
                            },
                            {
                                "name": "end",
                                "type": "Integer"
                            }
                        ],
                        "returntype": "Integer",
                        "safe": true
                    },
                    {
                        "name": "unregisterCandidate",
                        "offset": 133,
                        "parameters": [
                            {
                                "name": "pubkey",
                                "type": "PublicKey"
                            }
                        ],
                        "returntype": "Boolean",
                        "safe": false
                    },
                    {
                        "name": "vote",
                        "offset": 140,
                        "parameters": [
                            {
                                "name": "account",
                                "type": "Hash160"
                            },
                            {
                                "name": "voteTo",
                                "type": "PublicKey"
                            }
                        ],
                        "returntype": "Boolean",
                        "safe": false
                    }
                ],
                "events": [
                    {
                        "name": "Transfer",
                        "parameters": [
                            {
                                "name": "from",
                                "type": "Hash160"
                            },
                            {
                                "name": "to",
                                "type": "Hash160"
                            },
                            {
                                "name": "amount",
                                "type": "Integer"
                            }
                        ]
                    },
                    {
                        "name": "CandidateStateChanged",
                        "parameters": [
                            {
                                "name": "pubkey",
                                "type": "PublicKey"
                            },
                            {
                                "name": "registered",
                                "type": "Boolean"
                            },
                            {
                                "name": "votes",
                                "type": "Integer"
                            }
                        ]
                    },
                    {
                        "name": "Vote",
                        "parameters": [
                            {
                                "name": "account",
                                "type": "Hash160"
                            },
                            {
                                "name": "from",
                                "type": "PublicKey"
                            },
                            {
                                "name": "to",
                                "type": "PublicKey"
                            },
                            {
                                "name": "amount",
                                "type": "Integer"
                            }
                        ]
                    },
                    {
                        "name": "CommitteeChanged",
                        "parameters": [
                            {
                                "name": "old",
                                "type": "Array"
                            },
                            {
                                "name": "new",
                                "type": "Array"
                            }
                        ]
                    }
                ]
            },
            "features": {},
            "groups": [],
            "permissions": [
                {
                    "contract": "*",
                    "methods": "*"
                }
            ],
            "supportedstandards": [
                "NEP-17",
                "NEP-27"
            ],
            "trusts": [],
            "extra": null
        },
        "updatecounter": 2
    }
}
```

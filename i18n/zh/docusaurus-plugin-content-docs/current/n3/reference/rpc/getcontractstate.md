# getcontractstate 方法

根据合约脚本散列或原生合约名称，查询合约的信息。
:::note
 此方法由插件提供，需要安装 [RpcServer](https://github.com/neo-project/neo-modules/releases) 插件才可以调用。
:::

## 参数说明

script_hash / name：合约脚本散列或者原生合约的名称。

因为用户部署的合约名称可重复，所以这里搜索的合约名称仅限于原生合约。

## 调用示例

请求正文：

```json
{
  "jsonrpc": "2.0",
  "method": "getcontractstate",
  "params": ["neotoken"],
  "id": 1
}
```

或

```json
{
  "jsonrpc": "2.0",
  "method": "getcontractstate",
  "params": ["0xef4073a0f2b305a38ec4050e4d3d28bc40ea63f5"],
  "id": 1
}
```

响应正文（Neo N3 主网上的 NeoToken，记录于 2026 年 12 月 28 日）：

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


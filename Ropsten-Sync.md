### Windows config file:
`configs/ropsten_windows.config.json`

### Linux / MacOS config file:
`configs/ropsten_posix.config.json`

### Run command:
`dotnet Nethermind.Runner.dll --config configs/ropsten_windows.config.json --baseDbPath C:\nethermind_db`

...config output logs to console first

Enter 'e' to exit

Initializing Ethereum|

Generating private key for the node (no node key in configuration)|

Loading chain spec from chainspec\ropsten.json|

DB WriteBufferSize: 67108864|

DB WriteBufferNumber: 6|

DB BlockCacheSize: 67108864|

DB CacheIndexAndFilterBlocks: True|

Block tree initialized, last processed is 0, best queued is 0, best known is 0|

Found no blocks to load from DB.|

Completed loading blocks from DB at block 0|

Loaded all blocks from DB|

Initializing persisted peers: 0.|

Starting Discovery UDP Channel: 192.168.1.13:30312|

Added persisted discovery nodes: 0|

Node is up and listening on 192.168.1.13:30312|

enode://0x54772ab92bdb7ccb78d10b44314e5e189c29de6d9930bf87cbbf8caca1ef8dd763814cde0e75335a6d52c3e25369c8d5851c230b692558d0cbeedf9b1834f6b2@192.168.1.13:30312|

Initializing JsonRPC|

Running server, url: http://127.0.0.1:8545|

Connected to 3 bootnodes, 4 trusted/persisted nodes|

Discovery App initialized.|

Starting http service, modules: Eth, Net, Web3, Db, Shh, Nethm, Debug|

Sync peers 1(1)/25 (sync in progress with [Peer|51c4b16b0b0f|0/4379523|Parity-Ethereum/v2.1.4-beta-bee2cb8-20181028/x86_64-linux-gnu/rustc1.30.0])|

JsonRPC initialization completed|

Processed blocks up to         1 in  14,192ms, mgasps    0.00 total    0.00, tps    0.00 total    0.00, bps    0.00 total    0.00, recv queue 0, proc queue 59|

Processed blocks up to       510 in   6,348ms, mgasps    0.20 total    0.06, tps    3.47 total    1.07, bps   80.18 total   24.78, recv queue 0, proc queue 0|


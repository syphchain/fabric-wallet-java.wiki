
### 设计

通过 Gateway 来管理所有的网络，在 Fabric 中，一个 channel 就是一个链

##### Gateway

```
1. client (from connection profile, e.g. network-config.yaml)
2. wallet
3. networks (channels)
4. profiles and options
5. currentIdentity
```

#### Network

```
1. 所属 gateway
2. channel
3. 合约集合 contracts
4. peerMap
5. eventHubFactory
6. queryHandler
7. initialized ?
```

#### contract (chaincode)

```
1. network
2. channel
3. chaincodeId
4. gateway
5. namespace
6. submitTransaction()
```

#### Transaction

```
1. constract (chaincode)
2. name
3. txId
4. transitMap
5. isInvoked
6. eventHandler
7. submit(args)
8. responseHanlder
```

#### Response

```
1. status
2. payload
```
# API List
SERVER: https://metastore.tidebit.network
01. Register Shop
02. Reset API Key
03. Job Status
04. Create Item
05. Create User
06. User List
07. User Detail
08. Mint ERC20
09. Transfer ERC20
10. Mint NFT
11. NFT Detail
12. Transfer NFT
13. Check Owner
14. Burn NFT
15. User History
16. NFT History

## Register Content Provider
POST /api/v1/contentProvider
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Register Content Provider",
  "payload": {
    "cpID": "CP00000001",
    "apiKey": "aTCVVquS6fgsChy4rDzUgFQG",
    "apiSecret": "eE6cDFL9k3ANm79Lz35sSNy3"
  }
}
```

## Reset API Key
POST /api/v1/contentProvider/:cpID/reset
- apiKey
- apiSecret
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Replace API Key",
  "payload": {
    "cpID": "CP00000001",
    "apiKey": "dEKRm2Lnq2JV6UuGuUcuT73T",
    "apiSecret": "AHM5CXSE2muQ8NnjnUbZHtJZ"
  }
}
```

## Job Status
GET /api/v1/job/:jID?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "status": "processing / done / something wrong",
    "success": true / false / null,
    "finish": false,
    "data": {}
  }
}
```

## Create Game
POST /api/v1/game?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "name": "My Awesome Game",
  "description": "It a cool, fantastic, and charming world"
}
```
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "status": "processing",
    "success": true,
    "finish": false
  }
}
```

## Create User
POST /api/v1/user?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "userID": "feTteE58nPqVqyGUPE3LS4m2"
}
```
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "userID": "feTteE58nPqVqyGUPE3LS4m2",
    "address": "0x048Adee1B0E93b30f9F7b71f18b963cA9bA5dE3b"
  }
}
```

## User List
GET /api/v1/user?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "List User",
  "payload": [
    {
      "userID": "feTteE58nPqVqyGUPE3LS4m2",
      "address": "0x048Adee1B0E93b30f9F7b71f18b963cA9bA5dE3b"
    }
  ]
}
```

## User Detail
GET /api/v1/user/:userID?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "User Detail",
  "payload": {
    "userID": "feTteE58nPqVqyGUPE3LS4m2",
    "address": "0x048Adee1B0E93b30f9F7b71f18b963cA9bA5dE3b",
    "createTime": 1640192131,
    "assets": {
      "erc20": [
        { "name": "my awesome token", "balance": "341000000000000" }
      ],
      "erc721": [
        { "contract": "0xd5a149a2E906613CB2e5c0FFf675AF2636Cf77bF", "tokenID": "1" }
      ]
    }
  }
}
```

## Mint ERC20
POST /api/v1/store/:storeID/erc20/mint?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "userID": "feTteE58nPqVqyGUPE3LS4m2",
  "amount": 100000000000000
}
```
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Mint ERC20: feTteE58nPqVqyGUPE3LS4m2"
}
```

## Transfer ERC20
POST /api/v1/game/:gameID/erc20/transfer?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "fromUserID": "feTteE58nPqVqyGUPE3LS4m2",
  "toUserID": "feTteE58nPqVqyGUPE3LS4m2",
  "amount": 100000000000000
}
```

## Mint NFT
POST /api/v1/store/:storeID/nft/mint?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "userID": "feTteE58nPqVqyGUPE3LS4m2",
  "address": "0x048Adee1B0E93b30f9F7b71f18b963cA9bA5dE3b",
  "assetID": "feTteE58nPqVqyGUPE3LS4m2",
  "name": "EmeralSword",
  "file": "https://google.com/EmeralSword.png"
  "data": { "maxlength": "200 bytes" }
}
```
```
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "txHash": "0x0a69348e33b0f38275b48459f4aada15b8fa33dda0765e72b9d6a7f982e770eb",
    "contract": "0x7802386e565561E7b0a13A029beb026D9546305a",
    "status": "processing",
    "success": true,
    "finish": false
  }
}
```
JOB RESULT:
```JSON
{
  "nftID": "0xd5a149a2E906613CB2e5c0FFf675AF2636Cf77bF-1",
  "contract": "0xd5a149a2E906613CB2e5c0FFf675AF2636Cf77bF",
  "tokenID": "1"
}
```

## NFT Detail
GET /api/v1/game/:gameID/nft/:nftID/detail?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "NFT Detail",
  "payload": {
    "contract": "0x2fcC8f10D5Ef02A5Fd04d4B4BffF45d11e0f8ca9",
    "nftID": "0x1",
    "owner": "feTteE58nPqVqyGUPE3LS4m2",
    "assetID": "feTteE58nPqVqyGUPE3LS4m2",
    "name": "EmeralSword",
    "file": "https://google.com/EmeralSword.png"
    "data": { "maxlength": "200 bytes" }
  }
}
```
```
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "status": "processing",
    "success": true,
    "finish": false
  }
}
```

## Transfer NFT
POST /api/v1/game/:gameID/nft/:nftID/transfer?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "fromUserID": "feTteE58nPqVqyGUPE3LS4m2",
  "toUserID": "feTteE58nPqVqyGUPE3LS4m2"
}
```
```
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "status": "processing",
    "success": true,
    "finish": false
  }
}
```

## Check Owner
GET /api/v1/game/:gameID/nft/:nftID/owner/:userID?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Check Owner: {nftID}"
}
```

## Burn NFT
POST /api/v1/store/:storeID/nft/:nftID/burn?apiKey=dEKRm2Lnq2JV6UuGuUcuT73T
```json
{
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Burn NFT: {nftID}"
}
```
```
  "powerby": "MetaStore API v1.0.0",
  "success": true,
  "code": "00000000",
  "message": "Job Status",
  "payload": {
    "jID": "1f7018f81b09ef027ff2abad58ba129fd41a61ea91d1c418478322c26d6eae3a",
    "status": "processing",
    "success": true,
    "finish": false
  }
}
```

## User History
```
```

## NFT History

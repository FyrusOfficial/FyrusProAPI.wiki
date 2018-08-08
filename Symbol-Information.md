> Interface address：https://fyrus.pro/api/v1/market/symbols

> Request method：GET

> Parameters  None

> Example
```
# Response
{
    "status": 200,
    "data": {
        "bch_usdt": {
            "symbol": "bch_usdt",
            "price": "578.13",
            "baseVolume": "616.91"
        },
        "btc_usdt": {
            "symbol": "btc_usdt",
            "price": "6260.09",
            "baseVolume": "325556.02"
        },
        "eth_usdt": {
            "symbol": "eth_usdt",
            "price": "356.78",
            "baseVolume": "6020.18"
        },
        "ltc_usdt": {
            "symbol": "ltc_usdt",
            "price": "61.93",
            "baseVolume": "341.73"
        }
    }
}
```
> Return value description  

| Parameter Name | Type | Description |
  | --- | --- |--- |
  | symbol | String | Trading pair |
  | price | String | Latest price to 2 decimal places |
  | baseVolume | String | Latest 24h volume to 2 decimal places |
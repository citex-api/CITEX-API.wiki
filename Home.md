### **Public Rest API for Citex**

# General API Information
* The base endpoint is: "https://api.citex.co.kr/v1".
* All endpoints return either a JSON object.
* Any endpoint can return Empty list which cause request FAILED.
```javascript
[]
```
* For `GET` endpoints, parameters must be sent as a `string` or `int`.

# LIMITS
* All API request rate limit is `1 time/sec`. It will cause request failed if request more than 1 time/sec. `Suggestion:` Every time to request, make sure the response include right data.

# OUTLOOK

[Public API Endpoints](#public-api-endpoints)

    1.[Fetch Exchange Infomation](#Fetch Exchange Infomation)
    2.Fetch Tickers Data
    3.Fetch Orderbook Data
    4.Fetch Historical Trades Data
    5.Fetch Candelstick Data


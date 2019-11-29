# websocket API

简介

```
websocket API 是交易所面向外部开发者提供的开发接口。
```

------

更新历史

| 版本        | 时间       | 说明          | 作者     |
| --------- | -------- | ----------- | ------ |
| v1.0.0 | 20191129 | 新建文档        | gcoxin |

------

## 一、全局规则

#### 接口规则

- 所有接口均需要提前订阅
- 采用websocket方式推送
- 接口统一推送数据为 JSON 格式订阅
- 当某一字段无数据时，该字段不返回数据（若返回类型为数组，则会返回空数组）
- 订阅客户端若链接断掉，请自行制定断线重连策略进行重新链接及订阅
- 客户端需要通过特定方式发送指定的参数进行订阅

#### 订阅参数约定

##### 1.公共行情订阅参数

```
1. 服务端域名与端口：
   host:emqtt.gcoxin.com
   port:1883
   (注：Javascript中请使用host:emqtt.gcoxin.com,port:443,isSSL:true)
2. 客户端ID：
   每个用户拥有自己的客户端ID，若不按以下规则，可能接收不了服务端推送的数据。
   客户端ID生成方式：md5(access_key) + md5(email) + md5(topic)
   即：将自身的API access_key与email账号、订阅的完整topic分别做32位md5后进行拼接
3. 订阅者用户名(userName):
   api_subscriber
4. 订阅者识别码(userCode):
   xxxxxx
5. 订阅topic:
   topic=$env$subTopic
   其中$env=exchange_local，$subTopic详见下方详细接口定义
```


------



## 二、详细接口定义

### 接口列表

```
1. 行情

1.1 深度行情(最新深度图数据)

1.2 价格行情(最新订单簿数据)

1.3 分时行情(最新K线数据)

1.4 实时成交行情（最新成交行情数据）
```

### API 接口定义

#### 1.行情

##### 1.1 深度行情(最新深度图数据)

 功能描述: 

订阅当前深度图行情数据（买盘和卖盘每次最多各返50条）

 订阅topic: 

```
$env/api/ws/v1/market/depth/$topicSymbol
```

 推送频率: 

```
每秒1次
```

 topic参数说明: 

| 字段名         | 填写类型 | 描述    |
| ----------- | ---- | ----- |
| topicSymbol | 必填   | 订阅交易对 |

 推送字段说明: 

| 字段名          | 描述            |
| ------------ | ------------- |
| symbol       | 交易对           |
| depthPercent | 深度百分比         |
| asksMinPrice | 卖一价           |
| bidsMaxPrice | 买一价           |
| asks         | 卖盘深度数据        |
| bids         | 买盘深度数据        |
| price        | 委托价格          |
| quantity     | 数量            |
| stepValue    | 步幅(待移除字段，请忽略) |

 topic示例： 

```
exchange_local/api/ws/v1/market/depth/BTC_USD
```

 推送示例: 

```
{"symbol":"BTC/USD","asks":[{"price":"6681.39","quantity":"25.1470","stepValue":null},{"price":"6688.06","quantity":"50.7548","stepValue":null},{"price":"6694.74","quantity":"73.7040","stepValue":null},{"price":"6701.41","quantity":"99.5820","stepValue":null},{"price":"6708.09","quantity":"121.3416","stepValue":null},{"price":"6714.76","quantity":"146.3899","stepValue":null},{"price":"6721.44","quantity":"167.2699","stepValue":null},{"price":"6728.11","quantity":"191.5654","stepValue":null},{"price":"6734.79","quantity":"216.1048","stepValue":null},{"price":"6741.46","quantity":"241.8331","stepValue":null},{"price":"6748.14","quantity":"263.7908","stepValue":null},{"price":"6754.81","quantity":"289.2063","stepValue":null},{"price":"6761.49","quantity":"307.2237","stepValue":null},{"price":"6768.16","quantity":"327.0794","stepValue":null},{"price":"6774.84","quantity":"348.9058","stepValue":null},{"price":"6781.51","quantity":"362.0316","stepValue":null},{"price":"6788.19","quantity":"377.8478","stepValue":null},{"price":"6794.86","quantity":"390.7546","stepValue":null},{"price":"6801.53","quantity":"404.5182","stepValue":null},{"price":"6808.21","quantity":"418.8692","stepValue":null},{"price":"6814.88","quantity":"430.9434","stepValue":null},{"price":"6821.56","quantity":"444.9484","stepValue":null},{"price":"6828.23","quantity":"453.2668","stepValue":null},{"price":"6834.91","quantity":"464.4291","stepValue":null},{"price":"6841.58","quantity":"474.2563","stepValue":null},{"price":"6848.26","quantity":"483.8511","stepValue":null},{"price":"6854.93","quantity":"491.3878","stepValue":null},{"price":"6861.61","quantity":"497.8821","stepValue":null},{"price":"6868.28","quantity":"505.1597","stepValue":null},{"price":"6874.96","quantity":"509.4884","stepValue":null},{"price":"6881.63","quantity":"513.9862","stepValue":null},{"price":"6888.31","quantity":"517.1398","stepValue":null},{"price":"6894.98","quantity":"518.6871","stepValue":null},{"price":"6901.66","quantity":"520.9932","stepValue":null},{"price":"6908.33","quantity":"521.4774","stepValue":null},{"price":"6915.00","quantity":"522.2706","stepValue":null},{"price":"6921.68","quantity":"522.8107","stepValue":null},{"price":"6928.35","quantity":"522.8107","stepValue":null},{"price":"6935.03","quantity":"523.0449","stepValue":null},{"price":"6941.70","quantity":"523.5768","stepValue":null},{"price":"6948.38","quantity":"523.8180","stepValue":null},{"price":"6955.05","quantity":"524.0642","stepValue":null},{"price":"6961.73","quantity":"525.0642","stepValue":null},{"price":"6968.40","quantity":"525.0642","stepValue":null},{"price":"6975.08","quantity":"525.2080","stepValue":null},{"price":"6981.75","quantity":"525.2080","stepValue":null},{"price":"6988.43","quantity":"525.2080","stepValue":null},{"price":"6995.10","quantity":"525.2080","stepValue":null},{"price":"7001.78","quantity":"525.2080","stepValue":null},{"price":"7008.45","quantity":"525.2080","stepValue":null}],"bids":[{"price":"6674.72","quantity":"0.0000","stepValue":null},{"price":"6668.04","quantity":"0.8490","stepValue":null},{"price":"6661.37","quantity":"0.8490","stepValue":null},{"price":"6654.69","quantity":"0.8490","stepValue":null},{"price":"6648.02","quantity":"0.8490","stepValue":null},{"price":"6641.34","quantity":"0.8490","stepValue":null},{"price":"6634.67","quantity":"0.8490","stepValue":null},{"price":"6627.99","quantity":"0.8490","stepValue":null},{"price":"6621.32","quantity":"0.8490","stepValue":null},{"price":"6614.64","quantity":"2.1055","stepValue":null},{"price":"6607.97","quantity":"4.7561","stepValue":null},{"price":"6601.29","quantity":"8.1367","stepValue":null},{"price":"6594.62","quantity":"11.8820","stepValue":null},{"price":"6587.94","quantity":"14.1855","stepValue":null},{"price":"6581.27","quantity":"16.6696","stepValue":null},{"price":"6574.59","quantity":"17.3605","stepValue":null},{"price":"6567.92","quantity":"19.0313","stepValue":null},{"price":"6561.24","quantity":"19.9267","stepValue":null},{"price":"6554.57","quantity":"20.2487","stepValue":null},{"price":"6547.90","quantity":"21.0806","stepValue":null},{"price":"6541.22","quantity":"21.6186","stepValue":null},{"price":"6534.55","quantity":"21.6903","stepValue":null},{"price":"6527.87","quantity":"21.6903","stepValue":null},{"price":"6521.20","quantity":"21.7744","stepValue":null},{"price":"6514.52","quantity":"21.7744","stepValue":null},{"price":"6507.85","quantity":"21.8855","stepValue":null},{"price":"6501.17","quantity":"22.0919","stepValue":null},{"price":"6494.50","quantity":"27.4866","stepValue":null},{"price":"6487.82","quantity":"33.9069","stepValue":null},{"price":"6481.15","quantity":"41.4284","stepValue":null},{"price":"6474.47","quantity":"47.8954","stepValue":null},{"price":"6467.80","quantity":"53.0933","stepValue":null},{"price":"6461.12","quantity":"64.5647","stepValue":null},{"price":"6454.45","quantity":"74.4489","stepValue":null},{"price":"6447.77","quantity":"87.5970","stepValue":null},{"price":"6441.10","quantity":"98.2651","stepValue":null},{"price":"6434.43","quantity":"107.6162","stepValue":null},{"price":"6427.75","quantity":"116.6642","stepValue":null},{"price":"6421.08","quantity":"125.1862","stepValue":null},{"price":"6414.40","quantity":"135.8994","stepValue":null},{"price":"6407.73","quantity":"140.7876","stepValue":null},{"price":"6401.05","quantity":"148.7841","stepValue":null},{"price":"6394.38","quantity":"155.9597","stepValue":null},{"price":"6387.70","quantity":"161.8693","stepValue":null},{"price":"6381.03","quantity":"165.4503","stepValue":null},{"price":"6374.35","quantity":"169.8934","stepValue":null},{"price":"6367.68","quantity":"173.5712","stepValue":null},{"price":"6361.00","quantity":"176.1769","stepValue":null},{"price":"6354.33","quantity":"179.1493","stepValue":null},{"price":"6347.65","quantity":"181.3822","stepValue":null}],"depthPercent":"0.01","asksMinPrice":"6674.89","bidsMaxPrice":"6674.56"}
```

------

##### 1.2 价格行情(最新订单簿数据)

 功能描述: 

订阅当前订单簿行情数据（买盘和卖盘每次最多各返15条）

  订阅topic: 

```
$env/api/ws/v1/market/orderBook/$topicSymbol/$step
```

  推送频率：

```
每1~2秒1次（视客户端网络情况，客户端接收到的时间有所不同）
```

 topic参数说明: 

| 字段名         | 填写类型 | 描述                                       |
| ----------- | ---- | ---------------------------------------- |
| topicSymbol | 必填   | 订阅交易对                                    |
| step        | 必填   | 聚合深度(交易对计价币为法币的，step可选值:1.0，0.1，0.01；交易对计价币不为法币的，step可选值:0.0001，0.000001，0.00000001) |

 推送字段说明: 

| 字段名        | 描述                                   |
| ---------- | ------------------------------------ |
| symbol     | 交易对                                  |
| step       | 深度                                   |
| timestamp  | 时间戳(毫秒数)                             |
| limitSize  | 订单最大推送条数                             |
| asks       | 卖盘深度数据                               |
| bids       | 买盘深度数据                               |
| limitPrice | 委托价格,注：币币交易对精度为小数点后8位，法币交易对精度为小数点后两位 |
| quantity   | 数量,注:精度为4位小数                         |
| amount     | 待移除字段，请忽略                            |

 topic示例： 

```
exchange_local/api/ws/v1/market/orderBook/BTC_USD/0.01
```

 推送示例: 

```
{"asks":[{"amount":"349.76","limitPrice":"6674.89","quantity":"0.0524"},{"amount":"1601.32","limitPrice":"6674.96","quantity":"0.2399"},{"amount":"1744.18","limitPrice":"6675.02","quantity":"0.2613"},{"amount":"3495.73","limitPrice":"6675.08","quantity":"0.5237"},{"amount":"1987.85","limitPrice":"6675.13","quantity":"0.2978"},{"amount":"1614.04","limitPrice":"6675.14","quantity":"0.2418"},{"amount":"556.03","limitPrice":"6675.15","quantity":"0.0833"},{"amount":"3542.57","limitPrice":"6675.29","quantity":"0.5307"},{"amount":"1948.53","limitPrice":"6675.34","quantity":"0.2919"},{"amount":"1073.40","limitPrice":"6675.39","quantity":"0.1608"},{"amount":"1230.94","limitPrice":"6675.40","quantity":"0.1844"},{"amount":"1293.70","limitPrice":"6675.47","quantity":"0.1938"},{"amount":"1696.24","limitPrice":"6675.50","quantity":"0.2541"},{"amount":"1169.55","limitPrice":"6675.52","quantity":"0.1752"},{"amount":"658.87","limitPrice":"6675.55","quantity":"0.0987"}],"bids":[{"amount":"5666.70","limitPrice":"6674.56","quantity":"0.8490"},{"amount":"817.97","limitPrice":"6617.89","quantity":"0.1236"},{"amount":"336.18","limitPrice":"6617.84","quantity":"0.0508"},{"amount":"1715.64","limitPrice":"6616.43","quantity":"0.2593"},{"amount":"1926.69","limitPrice":"6616.40","quantity":"0.2912"},{"amount":"1663.90","limitPrice":"6615.92","quantity":"0.2515"},{"amount":"1404.30","limitPrice":"6614.73","quantity":"0.2123"},{"amount":"448.47","limitPrice":"6614.69","quantity":"0.0678"},{"amount":"1738.04","limitPrice":"6613.57","quantity":"0.2628"},{"amount":"945.71","limitPrice":"6613.39","quantity":"0.1430"},{"amount":"1605.04","limitPrice":"6613.28","quantity":"0.2427"},{"amount":"942.30","limitPrice":"6612.69","quantity":"0.1425"},{"amount":"1768.89","limitPrice":"6612.68","quantity":"0.2675"},{"amount":"840.35","limitPrice":"6611.76","quantity":"0.1271"},{"amount":"1350.11","limitPrice":"6611.72","quantity":"0.2042"}],"limitSize":15,"step":"0.01","symbol":"BTC/USD","timestamp":1532686075803}
```

------

##### 1.3 分时行情(最新K线数据)

 功能描述: 

根据K线周期获取K线行情数据(每次推送1条数据)

 订阅topic: 

```
$env/api/ws/v1/market/kline/$topicSymbol/$range
```

 推送频率: 

```
每1~2秒1次（视客户端网络情况，客户端接收到的时间有所不同）
```

 请求参数: 

| 字段名         | 填写类型 | 描述                                       |
| ----------- | ---- | ---------------------------------------- |
| topicSymbol | 必填   | 订阅交易对                                    |
| range       | 必填   | K线周期(1分钟:60000，5分钟:300000，15分钟:900000，30分钟:1800000，1小时:3600000，2小时:7200000，4小时:14400000，6小时:21600000，12小时:43200000，1天:86400000，1周:604800000) |

 响应参数: 

| 字段名       | 描述       |
| --------- | -------- |
| symbol    | 交易对      |
| range     | K线周期     |
| timestamp | 时间戳(毫秒数) |
| quantity  | 交易量      |
| max       | 最高价      |
| min       | 最低价      |
| first     | 开盘价      |
| last      | 收盘价      |

 topic示例： 

```
exchange_local/api/ws/v1/market/kline/BTC_USD/60000
```

 推送示例: 

```
{"symbol":"BTC/USD","first":"6616.40","last":"6616.45","max":"6616.48","min":"6616.40","quantity":"31.76239814","timestamp":1532686140000}
```

------

##### 1.4 实时成交行情（最新成交行情数据）

 功能描述: 

请求最新成交行情数据（每次最多推送50条）

 订阅topic: 

```
$env/api/ws/v1/market/tickers/$topicSymbol
```

 推送频率: 

```
每1~2秒1次（视客户端网络情况，客户端接收到的时间有所不同）
```

 请求参数: 

| 字段名         | 填写类型 | 描述    |
| ----------- | ---- | ----- |
| topicSymbol | 必填   | 订阅交易对 |

 响应参数: 

| 字段名       | 描述                |
| --------- | ----------------- |
| symbol    | 交易对               |
| timestamp | 交易时间(时间戳)         |
| quantity  | 交易数量              |
| price     | 交易价格              |
| action    | 交易类型 BUY-买,SELL-卖 |

 请求示例： 

```
exchange_local/api/ws/v1/market/tickers/BTC_USD
```

 推送示例: 

```
[{"symbol":"BTC/USD","price":"6089.34","quantity":"0.4337","action":"BUY","timestamp":1532623321348},{"symbol":"BTC/USD","price":"6088.84","quantity":"0.0010","action":"BUY","timestamp":1532607467417},{"symbol":"BTC/USD","price":"6088.84","quantity":"0.2197","action":"SELL","timestamp":1532606712073},{"symbol":"BTC/USD","price":"6311.06","quantity":"0.1760","action":"BUY","timestamp":1532590562930},{"symbol":"BTC/USD","price":"6311.06","quantity":"0.0010","action":"SELL","timestamp":1532590547420},{"symbol":"BTC/USD","price":"6311.50","quantity":"0.8951","action":"SELL","timestamp":1532587958810},{"symbol":"BTC/USD","price":"6314.70","quantity":"0.0158","action":"SELL","timestamp":1532398791628},{"symbol":"BTC/USD","price":"6674.89","quantity":"0.0008","action":"SELL","timestamp":1532090050033},{"symbol":"BTC/USD","price":"6674.89","quantity":"0.0801","action":"SELL","timestamp":1531987659236},{"symbol":"BTC/USD","price":"6674.87","quantity":"0.2954","action":"SELL","timestamp":1531987655248},{"symbol":"BTC/USD","price":"6674.85","quantity":"0.1632","action":"SELL","timestamp":1531987653252},{"symbol":"BTC/USD","price":"6674.83","quantity":"0.1153","action":"SELL","timestamp":1531987651953},{"symbol":"BTC/USD","price":"6674.80","quantity":"0.2112","action":"SELL","timestamp":1531987651001},{"symbol":"BTC/USD","price":"6674.74","quantity":"0.2580","action":"SELL","timestamp":1531987646413},{"symbol":"BTC/USD","price":"6674.72","quantity":"0.1417","action":"SELL","timestamp":1531987643644},{"symbol":"BTC/USD","price":"6674.67","quantity":"0.2332","action":"SELL","timestamp":1531987642840},{"symbol":"BTC/USD","price":"6674.61","quantity":"0.1909","action":"BUY","timestamp":1531987599048},{"symbol":"BTC/USD","price":"6674.56","quantity":"0.1510","action":"BUY","timestamp":1531987571826},{"symbol":"BTC/USD","price":"6674.56","quantity":"0.0946","action":"BUY","timestamp":1531118165770},{"symbol":"BTC/USD","price":"6674.49","quantity":"0.1612","action":"BUY","timestamp":1531118165685}]
```
------

## 联系我们

```
如需帮助请通过以下方式联系我们：
1.email:it.support@gcoxin.com
```


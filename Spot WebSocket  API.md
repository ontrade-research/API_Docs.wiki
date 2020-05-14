# 现货WebSocket 行情 API

认证签名： 鉴权-Authentication 用户自⼰在火币网⽣成Access Key和Secret Key，Secret Key由用户自⼰保存，⽤户需提供Access Key。目前关于 apikey 申请和修改，请在“账户 - API 管理 ” 创建新API Key 填写备注(可选择绑定 ip)点击创建。其中 Access Key 为 API 访问密钥，Secret Key 为用户对请求进⾏签名的密钥(仅申请时可见)。用户按规则生成签名(Signature)。

交易功能 websocket 版本接⼝建立连接时首先要做鉴权操作，具体格式如下，

重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。

鉴权请求数据格式 {

"op": "auth",

"type": "api",

"AccessKeyId": "e2xxxxxx-99xxxxxx-84xxxxxx-7xxxx",

"SignatureMethod": "HmacSHA256",

"SignatureVersion": "2",

"Timestamp": "2017-05-11T15:19:30",

"Signature": "4F65x5A2bLyMWVQj3Aqp+B4w+ivaA7n5Oi2SuYtCJ9o=",

}

鉴权请求数据格式说明

| **字段名称**     | **类型** | **说明**                                                     |
| ---------------- | -------- | ------------------------------------------------------------ |
| op               | string   | 必填；操作名称，鉴权固定值为auth                             |
| type             | string   | 必填；认证方式 api表示接口认证，ticket 表示终端认证          |
| cid              | string   | 选填；Client请求唯一ID                                       |
| AccessKeyId      | string   | type的值为api时必填；API 访问密钥, 您申请的 APIKEY 中的 AccessKey |
| SignatureMethod  | string   | type的值为api时必填；签名方法, 用户计算签名的基于哈希的协议，此处使用 HmacSHA256 |
| SignatureVersion | string   | type的值为api时必填；签名协议的版本，此处使用 2              |
| Timestamp        | string   | type的值为api时必填；时间戳, 您发出请求的时间 (UTC 时区) 。在查询请求中包含此值有助于防止第三方截取您的请求。如:2017-05-11T16:22:06。再次强调是 (UTC 时区) |
| Signature        | string   | type的值为api时必填；签名, 计算得出的值，用于确保签名有效和未被篡改 |

注意： 为了减少已有用户的接入工作量，此处使用了与REST接口同样的签名算法进行鉴权。

请注意大小写

当type为api时，参数op，type，cid，Signature不参加签名计算

此处签名计算中请求方法固定值为GET,其余值请参考REST接口签名算法文档

步骤： 示例例参数签名(Signature)计算过程如下，

规范要计算签名的请求 因为使用 HMAC 进⾏签名计算时，使⽤不同内容计算得到的结果会完全 不同。所以在进⾏签名计算前，请先对请求进⾏规范化处理。

请求方法(GET 或 POST)，后面添加换行符 \n 。

GET\n

添加小写的访问地址，后面添加换行符\n。 api.hbdm.com\n

访问方法的路径，后面添加换行符\n。 /notification\n

按照ASCII码的顺序对参数名进行排序(使⽤ UTF-8 编码，且进⾏了 URI 编码，十六进制字符必须 大写，如‘:’会被编码为'%3A'，空格被编码为'%20')。例如，下面是请求参数的原始顺序，进⾏过 编码后。 AccessKeyId=e2xxxxxx-99xxxxxx-84xxxxxx- 7xxxx&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=2017-05- 11T15%3A19%3A30

按照以上顺序，将各参数使用字符’&’连接。

组成最终的要进行签名计算的字符串如下:

计算签名，将以下两个参数传入加密哈希函数: 要进行签名计算的字符串，进行签名的密钥(SecretKey)

得到签名计算结果并进行 Base64编码

将上述值作为参数Signature的取值添加到 API 请求中。 将此参数添加到请求时，必须将该值进⾏URI编码。

| **接口类型** | **接口数据类型** | **请求方法**                 | **类型** | **描述**                | **需要验签** |
| ------------ | ---------------- | ---------------------------- | -------- | ----------------------- | ------------ |
| Websocket    | 市场行情接口     | market.$symbol.kline.$period | sub      | 订阅 KLine 数据         | 否           |
| Websocket    | 市场行情接口     | market.$symbol.kline.$period | req      | 请求 KLine 数据         | 否           |
| Websocket    | 市场行情接口     | market.$symbol.depth.$type   | sub      | 订阅 Market Depth 数据  | 否           |
| Websocket    | 市场行情接口     | market.$symbol.depth.$type   | req      | 请求 Market Depth 数据  | 否           |
| Websocket    | 市场行情接口     | market.$symbol.detail        | sub      | 订阅 Market detail 数据 | 否           |
| Websocket    | 市场行情接口     | market.$symbol.detail        | req      | 请求 Market detail 数据 | 否           |
| Websocket    | 市场行情接口     | market.$symbol.trade.detail  | req      | 请求 Trade detail 数据  | 否           |
| Websocket    | 市场行情接口     | market.$symbol.trade.detail  | sub      | 订阅 Trade Detail 数据  | 否           |

## C++ API

| **业务类型** | **业务名称**           | **请求接口**           | **响应接口**             | **数据流** |
| ------------ | ---------------------- | ---------------------- | ------------------------ | ---------- |
| 登录         | 登录                   | ReqUserLogin           | OnRspUserLogin           | 对话流     |
| 登录         | 登出                   | ReqUserLogout          | OnRspUserLogout          | 对话流     |
| 交易         | 报单录入               | ReqOrderInsert         | OnRspOrderInsert         | 对话流     |
| 交易         | 报单操作               | ReqOrderAction         | OnRspOrderAction         | 对话流     |
| 私有回报     | 成交回报               | N/A                    | OnRtnTrade               | 私有流     |
| 私有回报     | 报单回报               | N/A                    | OnRtnOrder               | 私有流     |
| 私有回报     | 会员资金通知           | N/A                    | OnRtnTradingAccount      | 私有流     |
| 私有回报     | 报单录入错误回报       | N/A                    | OnErrRtnOrderInsert      | 私有流     |
| 私有回报     | 报单操作错误回报       | N/A                    | OnErrRtnOrderAction      | 私有流     |
| 公共通知     | 交易状态通知           | N/A                    | OnRtnInstrumentStatus    | 公共流     |
| 公共通知     | 增加交易对通知         | N/A                    | OnRtnInsInstrument       | 公共流     |
| 公共通知     | 删除交易对通知         | N/A                    | OnRtnDelInstrument       | 公共流     |
| 查询         | 会员资金查询请求       | ReqQryTradingAccount   | OnRspQryTradingAccount   | 查询流     |
| 查询         | 报单查询请求           | ReqQryOrder            | OnRspQryOrder            | 查询流     |
| 查询         | 成交单查询请求         | ReqQryTrade            | OnRspQryTrade            | 查询流     |
| 查询         | 会员客户查询请求       | ReqQryClient           | OnRspQryClient           | 查询流     |
| 查询         | 交易对查询请求         | ReqQryInstrument       | OnRspQryInstrument       | 查询流     |
| 查询         | 交易对交易状态查询请求 | ReqQryInstrumentStatus | OnRspQryInstrumentStatus | 查询流     |
| 查询         | 普通行情查询请求       | ReqQryMarketData       | OnRspQryMarketData       | 查询流     |
| 查询         | 客户手续费查询         | ReqQryPartClientFee    | OnRspQryPartClientFee    | 查询流     |
| 行情         | 主题查询               | ReqQryTopic            | OnRspQryTopic            | 查询流     |
| 行情         | 订阅主题               | ReqSubscribeTopic      | OnRspSubscribeTopic      | 对话流     |
| 行情         | 深度行情通知           | N/A                    | OnRtnDepthMarketData     | 私有流     |

## 订阅 KLine 数据 market.$symbol.kline.$period

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：

```
{
  "sub": "market.$symbol.kline.$period",
  "id": "id generate by client"
}
```

| 参数名称 | 是否必须 | 类型   | 描述    | 默认值 | 取值范围                                |
| -------- | -------- | ------ | ------- | ------ | --------------------------------------- |
| symbol   | true     | string | 交易对  |        | ETH/USDT, LTC/USDT, ETC/BTC, BCH/BTC... |
| period   | true     | string | K线周期 |        | 1min, 5min, 15min, 30min, 60min,day     |

**正确订阅的例子**

正确订阅

```
{
  "sub": "market.BTC/USDT.kline.1min",
  "id": "id1"
}
```

订阅成功返回数据的例子

```
{
  "id": "id1",
  "status": "ok",
  "subbed": "market.BTC/USDT.kline.1min",
  "ts": 1489474081631
}
```

之后每当 KLine 有更新时，client 会收到数据，例子

```
{
  "ch": "market.BTC/USDT.kline.1min",
  "ts": 1489474082831,
  "tick": {
    "id": 1489464480,
    "amount": 0.0,
    "count": 0,
    "open": 7962.62,
    "close": 7962.62,
    "low": 7962.62,
    "high": 7962.62,
    "vol": 0.0
  }
}
```

tick 说明

```
  "tick": {
    "id": K线id,
    "amount": 成交量,
    "count": 成交笔数,
    "open": 开盘价,
    "close": 收盘价,当K线为最晚的一根时，是最新成交价
    "low": 最低价,
    "high": 最高价,
    "vol": 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
  }
```

**错误订阅的例子**

错误订阅(错误的 symbol)

```
{
  "sub": "market.invalidsymbol.kline.1min",
  "id": "id2"
}
```

订阅失败返回数据的例子

```
{
  "id": "id2",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid topic market.invalidsymbol.kline.1min",
  "ts": 1494301904959
}
```

错误订阅(错误的 topic)

```
{
  "sub": "market.BTC/USDT.kline.3min",
  "id": "id3"
}
```

订阅失败返回数据的例子

```
{
  "id": "id3",
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid topic market.BTC/USDT.kline.3min",
  "ts": 1494310283622
}
```

## 请求 KLine 数据 market.$symbol.kline.$period

```
{
  "req": "market.$symbol.kline.$period",
  "id": "id generated by client",
  "from": 1533536947, //optional, type: long, 2017-07-28T00:00:00+08:00 至 2050-01-01T00:00:00+08:00 之间的时间点，单位：秒
  "to": 1533536947 //optional, type: long, 2017-07-28T00:00:00+08:00 至 2050-01-01T00:00:00+08:00 之间的时间点，单位：秒，必须比 from 大
}
```

| 参数名称 | 是否必须 | 类型   | 描述    | 默认值 | 取值范围                                |
| -------- | -------- | ------ | ------- | ------ | --------------------------------------- |
| symbol   | true     | string | 交易对  |        | ETH/USDT, LTC/USDT, ETC/BTC, BCH/BTC... |
| period   | true     | string | K线周期 |        | 1min, 5min, 15min, 30min, 60min,day     |

- 响应结果

`[t1, t5]` 假设有 t1 ~ t5 的K线.

- from: t1, to: t5, return [t1, t5].
- from: t5, to: t1, which t5 > t1, return [].
- from: t5, return [t5].
- from: t3, return [t3, t5].
- to: t5, return [t1, t5].
- from: t which t3 < t <t4, return [t4, t5].
- to: t which t3 < t <t4, return [t1, t3].
- from: t1 and to: t2, should satisfy 1501171200 < t1 < t2 < 2524579200.

```
一次最多300条
```

#### 请求 KLine 数据的例子

```
{
  "req": "market.BTC/USDT.kline.1min",
  "id": "id10"
}
```

返回数据的例子

```
{
  "rep": "market.BTC/USDT.kline.1min",
  "status": "ok",
  "id": "id10",
  "tick": [
    {
      "amount": 17.4805,
      "count":  27,
      "id":     1494478080,
      "open":   10050.00,
      "close":  10058.00,
      "low":    10050.00,
      "high":   10058.00,
      "vol":    175798.757708
    },
    {
      "amount": 15.7389,
      "count":  28,
      "id":     1494478140,
      "open":   10058.00,
      "close":  10060.00,
      "low":    10056.00,
      "high":   10065.00,
      "vol":    158331.348600
    },
    // more KLine data here
  ]
}
```

## 订阅 Market Depth 数据 market.$symbol.depth.$type

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：

```
{
  "sub": "market.$symbol.depth.$type",
  "id": "id generated by client"
}
```

| 参数名称 | 是否必须 | 类型   | 描述       | 默认值 | 取值范围                                 |
| -------- | -------- | ------ | ---------- | ------ | ---------------------------------------- |
| symbol   | true     | string | 交易对     |        | BTC/USDT, ETH/USDT, LTC/USDT, ETC/BTC... |
| type     | true     | string | Depth 类型 |        | step1, step2, step3, step4, step5        |

正确订阅例子

```
{
  "sub": "market.BTC/USDT.depth.step2",
  "id": "id1"
}
```

订阅成功返回数据的例子

```
{
  "id": "id1",
  "status": "ok",
  "subbed": "market.BTC/USDT.depth.step2",
  "ts": 1489474081631
}
```

之后每当 depth 有更新时，client 会收到数据，例子

```
{
  "ch": "market.BTC/USDT.depth.step2",
  "ts": 1489474082831,
  "tick": {
    "bids": [
    [9999.3900,0.0098], // [price, amount]
    [9992.5947,0.0560],
    // more Market Depth data here
    ]
    "asks": [
    [10010.9800,0.0099]
    [10011.3900,2.0000]
    //more data here
    ]
  }
}
```

tick 说明

```
  "tick": {
    "bids": [
    [买1价,买1量]
    [买2价,买2量]
    //more data here
    ]
    "asks": [
    [卖1价,卖1量]
    [卖2价,卖2量]
    //more data here
    ]
  }
```

## 请求 Market Depth 数据 market.$symbol.depth.$type

```
{
  "req": "market.$symbol.depth.$type",
  "id": "id generated by client"
}
```

#### 请求 Market Depth 数据的例子

```
{
  "req": "market.BTC/USDT.depth.step2",
  "id": "id10"
}
```

返回数据的例子：

```
{
  "rep": "market.BTC/USDT.depth.step2",
  "status": "ok",
  "id": "id10",
  "tick": {
    "bids": [
    [9999.3900,0.0098], // [price, amount]
    [9992.5947,0.0560],
    // more Market Depth data here
    ]
    "asks": [
    [10010.9800,0.0099]
    [10011.3900,2.0000]
    //more data here
    ]
  }
}
```

## 订阅 Trade Detail 数据 market.$symbol.trade.detail

```
{
  "sub": "market.$symbol.trade.detail",
  "id": "id generated by client"
}
```

| 参数名称 | 是否必须 | 类型   | 描述   | 默认值 | 取值范围                                |
| -------- | -------- | ------ | ------ | ------ | --------------------------------------- |
| symbol   | true     | string | 交易对 |        | ETH/USDT, LTC/USDT, ETC/BTC, BCH/BTC... |

正确订阅例子：

```
{
  "sub": "market.BTC/USDT.trade.detail",
  "id": "id1"
}
```

订阅成功返回数据的例子：

```
{
  "id": "id1",
  "status": "ok",
  "subbed": "market.BTC/USDT.trade.detail",
  "ts": 1489474081631
}
```

之后每当 Trade Detail 有更新时，client 会收到数据，例子：

```
{
  "ch": "market.BTC/USDT.trade.detail",
  "ts": 1489474082831,
  "tick": {
        "id": 14650745135,
        "ts": 1533265950234,
        "data": [
            {
                "amount": 0.0099,
                "ts": 1533265950234,
                "id": 146507451359183894799,
                "price": 401.74,
                "direction": "buy"
            },
            // more Trade Detail data here
        ]
    }

  ]
  }
}
```

data 说明：

```
  "data": [
    {
      "id":        消息ID,
      "price":     成交价,
      "time":      成交时间,
      "amount":    成交量,
      "direction": 成交方向,
      "tradeId":   成交ID,
      "ts":        时间戳
    }
  ]
```

## 请求 Trade Detail 数据 market.$symbol.trade.detail

```
{
  "req": "market.$symbol.trade.detail",
  "id": "id generated by client"
}
```

- 仅能获取最近 300 个 Trade Detail 数据

#### 请求 Trade Detail 数据的例子

```
{
  "req": "market.BTC/USDT.trade.detail",
  "id": "id11"
}
```

返回数据的例子：

```
{
  "rep": "market.BTC/USDT.trade.detail",
  "status": "ok",
  "id": "id11",
  "data": [
    {
      "id":        601595424,
      "price":     10195.64,
      "time":      1494495766,
      "amount":    0.2943,
      "direction": "buy",
      "tradeId":   601595424,
      "ts":        1494495766000
    },
    {
      "id":        601595423,
      "price":     10195.64,
      "time":      1494495711,
      "amount":    0.2430,
      "direction": "buy",
      "tradeId":   601595423,
      "ts":        1494495711000
    },
    // more Trade Detail data here
  ]
}
```

## 订阅 Market Detail 数据 market.$symbol.detail

```
{
  "req": "market.$symbol.detail",
  "id": "id generated by client"
}
```

- 仅返回当前 Market Detail

#### 订阅 Market Detail 数据的例子

```
{
  "sub": "market.BTC/USDT.detail",
  "id": "id12"
}
```

返回数据的例子：

```
{
  "ch": "market.BTC/USDT.detail",
  "status": "ok",
  "id": "id12",
  "tick": {
    "amount": 12224.2922,
    "open":   9790.52,
    "close":  10195.00,
    "high":   10300.00,
    "ts":     1494496390000,
    "id":     1494496390,
    "count":  15195,
    "low":    9657.00,
    "vol":    121906001.754751
  }
}
```

## 请求 Market Detail 数据 market.$symbol.detail

```
{
  "req": "market.$symbol.detail",
  "id": "id generated by client"
}
```

- 仅返回当前 Market Detail

#### 请求 Market Detail 数据的例子

```
{
  "req": "market.BTC/USDT.detail",
  "id": "id12"
}
```

返回数据的例子：

```
{
  "rep": "market.BTC/USDT.detail",
  "status": "ok",
  "id": "id12",
  "tick": {
    "amount": 12224.2922,
    "open":   9790.52,
    "close":  10195.00,
    "high":   10300.00,
    "ts":     1494496390000,
    "id":     1494496390,
    "count":  15195,
    "low":    9657.00,
    "vol":    121906001.754751
  }
}
```

# websocket 请求与订阅说明 

### 1. 数据压缩

WebSocket API 返回的所有数据都进行了 GZIP 压缩，需要 client 在收到数据之后解压，推荐使用pako。（[【pako】](https://github.com/nodeca/pako) 是一个支持压缩和解压 GZIP 的库）

### 2. WebSocket库

[【ws】](https://github.com/websockets/ws) 是 Node.js 下的 WebSocket 库。

### 3. 心跳

WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 `ping` message，对方返回 `pong` message。

WebSocket Server 发送心跳：

```
{"ping": 18212558000}
```

WebSocket Client 应该返回：

```
 {"pong": 18212558000}
```

注：返回的数据里面的 `"pong"` 的值为收到的 `"ping"` 的值 注：WebSocket Client 和 WebSocket Server 建立连接之后，WebSocket Server 每隔 `5s`（这个频率可能会变化） 会向 WebSocket Client 发起一次心跳，WebSocket Client 忽略心跳2次后，WebSocket Server 将会主动断开连接；WebSocket Client发送最近2次心跳message中的其中一个`ping`的值，WebSocket Server都会保持WebSocket连接。

```
┌────────┐                         ┌────────┐
│ Client │                         │ Server │
└───┬────┘                         └───┬────┘
    │         {"ping": 18212558000}  │
    │<─────────────────────────────────┤
    │                                  │ wait 5s
    │                                  ├───┐
    │                                  │<──┘
    │         {"ping": 18212558000}  │
    │<─────────────────────────────────┤
    │                                  │
    │ {"pong": 18212558000}          │
    ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄>│
    │                                  │
```

注：WebSocket Client 发送最近2次心跳 message 中的其中一个 `"ping"` 的值，WebSocket Server 都会保持 WebSocket 连接

```
┌────────┐                         ┌────────┐
│ Client │                         │ Server │
└───┬────┘                         └───┬────┘
    │         {"ping": 1523778470416}  │
    │<─────────────────────────────────┤
    │                                  │ wait 5s
    │                                  ├───┐
    │                                  │<──┘
    │         {"ping": 1523778475416}  │
    │<─────────────────────────────────┤
    │                                  │ wait 5s
    │                                  ├───┐
    │                                  │<──┘
    │                                  │
    │                                  │ close WebSocket connection
    │                                  ├───┐
    │                                  │<──┘
    │                                  │
```
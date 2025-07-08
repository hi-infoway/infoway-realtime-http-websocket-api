> [中文](./market_trading_day.md)

# GET获取市场的交易日信息

获取不同市场的交易日信息，包含全天交易日以及半天交易日

## 接口说明

该接口是获取不同市场的交易日信息，包含全天交易日以及半天交易日

## 请求频率

跟其他接口请求频率使用同一个频率限制。具体每秒请求次数根据套餐决定。可以参考[接口限制说明](../../http_api_limitations_cn.md)

## 错误码说明

参考[错误码说明](../../error_code_description_cn.md)

## 接口地址

- 基本路径：`/common/basic/markets/trading_days`
- 完整路径：`https://data.infoway.io/common/basic/markets/trading_days`

## 请求头

| 参数     | 类型     | 必填 | 描述           |
|--------|--------|----|--------------|
| apiKey | String | 是  | 您套餐中的API Key |

## Request param入参说明

| 参数       | 类型     | 必填 | 描述                  | 示例值        |
|----------|--------|----|---------------------|------------|
| market   | String | 是  | 市场                  | US, HK, CN |
| beginDay | String | 是  | 开始日期，使用 YYYYMMDD 格式 | 20230101   |
| endDay   | String | 是  | 结束时间，使用 YYYYMMDD 格式 | 20230301   |

## 返回示例

```json
{
  "ret": 200,
  "msg": "success",
  "traceId": "46fbf427-a30e-48ff-8760-9fb20025c667",
  "data": {
    "trade_days": [
      "20230221",
      "20230222",
      "20230223",
      "20230224",
      "20230227",
      "20230228",
      "20230301"
    ],
    "half_trade_days": []
  }
}
```

| 字段名             | 类型   | 必填 | 描述                | 示例值      |
|-----------------|------|----|-------------------|----------|
| trade_days      | List | 否  | 交易日，使用 YYYMMDD 格式 | 20230101 |
| half_trade_days | List | 否  | 半日市，使用 YYYMMDD 格式 | 20230101 |

# 官网地址：

[https://infoway.io/](https://infoway.io/)

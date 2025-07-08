> [中文](./market_trading_time.md)

# GET获取市场的交易时间

## 接口说明

该接口是获取不同市场的基本交易时间

## 请求频率

跟其他接口请求频率使用同一个频率限制。具体每秒请求次数根据套餐决定。可以参考[接口限制说明](../../http_api_limitations_cn.md)

## 错误码说明

参考[错误码说明](../../error_code_description_cn.md)

## 接口地址

- 基本路径：`/common/basic/markets`
- 完整路径：`https://data.infoway.io/common/basic/markets`

## 请求头

| 参数     | 类型     | 必填 | 描述           |
|--------|--------|----|--------------|
| apiKey | String | 是  | 您套餐中的API Key |

## 返回示例

```json
{
  "ret": 200,
  "msg": "success",
  "traceId": "7b32f9db-852b-4234-aafb-5766f9ba385e",
  "data": [
    {
      "market": "CN",
      "remark": "A 股市场",
      "trade_schedules": [
        {
          "begin_time": "09:30:00",
          "end_time": "11:30:00",
          "type": "NormalTrade"
        },
        {
          "begin_time": "13:00:00",
          "end_time": "14:57:00",
          "type": "NormalTrade"
        }
      ]
    },
    {
      "market": "HK",
      "remark": "港股市场",
      "trade_schedules": [
        {
          "begin_time": "09:30:00",
          "end_time": "12:00:00",
          "type": "NormalTrade"
        },
        {
          "begin_time": "13:00:00",
          "end_time": "16:00:00",
          "type": "NormalTrade"
        }
      ]
    },
    {
      "market": "US",
      "remark": "美股市场",
      "trade_schedules": [
        {
          "begin_time": "04:00:00",
          "end_time": "09:30:00",
          "type": "PreTrade"
        },
        {
          "begin_time": "09:30:00",
          "end_time": "16:00:00",
          "type": "NormalTrade"
        },
        {
          "begin_time": "16:00:00",
          "end_time": "20:00:00",
          "type": "PostTrade"
        }
      ]
    }
  ]
}
```

| 字段名             | 类型     | 必填 | 描述     | 示例值         |
|-----------------|--------|----|--------|-------------|
| market          | String | 是  | 市场     | US          |
| remark          | String | 是  | 备注     | 美股市场        |
| trade_schedules | arr    | 是  | 交易时间集合 |             |
| - begin_time    | String | 是  | 开始时间   | 04:00:00    |
| - end_time      | String | 是  | 结束时间   | 09:30:00    |
| type            | String | 是  | 时间类型   | PreTrade:盘前 |

# 官网地址：

[https://infoway.io/](https://infoway.io/)

> [中文](./request_response_description_cn.md)

# 请求协议以及响应格式

包括HTTP请求以及WEBSOCKET请求

## 1、HTTP请求协议以及响应协议

### 1.1、请求头

所有HTTP接口均为GET请求，需要在请求头Headers里面固定设置您的API Key
![请求头](./img/requestHeader.png)

### 1.1、响应格式

```json
{
  "ret": 200,
  "msg": "success",
  "traceId": "698f920a-c53b-401c-bfac-4ea46b9b8f12",
  "data": [
  ]
}
```

| 字段      | 描述                    |
|---------|-----------------------|
| ret     | 响应码。200为正常响应（[错误码](error_code_description_cn.md)） |
| msg     | success               |
| tradeId | 由系统生成的唯一ID            |
| data    | 响应数据返回                |

## 2、Websocket

所有类型的WebSocket连接，地址相同，仅参数不同，详情请看[Websocket订阅地址说明](websocket_interface/websocket_address.md)和[Websocket代码示例](websocket_interface/websocket_example.md)。

# 官网地址：

[https://infoway.io/](https://infoway.io/)



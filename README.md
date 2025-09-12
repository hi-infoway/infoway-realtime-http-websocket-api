> [中文](./README.md)

# Infoway实时行情数据接口

Infoway 提供毫秒级金融行情数据API。支持逐笔成交/订单簿快照等颗粒度，兼容RESTful API和WebSocket，满足高频量化、资产管理系统、行情终端等场景需求。

## 覆盖品种

- 股票 (A股、港股、美股)
- 外汇
- 加密货币
- 商品期货

## 产品特点
- 服务稳定
- 延迟低至150ms
- WebSocket高频推送
- 简单易接入

## 接入指南

- [快速开始](quick_start_cn.md)

## 接口介绍

### 错误码说明

- [错误码说明](./error_code_description_cn.md)

### 产品Code列表

[接口文档](http_interface/basic/query_product_list.md)

### HTTP接口

- [查询市场交易日信息](http_interface/basic/market_trading_day.md)
- [查询市场交易时间段信息](http_interface/basic/market_trading_time.md)
- [查询产品基本信息](http_interface/basic/query_product_basic_info.md)
- [查询产品列表](http_interface/basic/query_product_list.md)
- [批量查询买卖盘口数据](http_interface/quote/batch_depth.md)
- [批量查询K线接口](http_interface/quote/batch_kline.md)
- [批量查询成交明细接口](http_interface/quote/batch_trade.md)

### WebSocket接口

- [实时买卖盘口订阅](websocket_interface/subscription/realtime_depth_subscription.md)
- [实时K线订阅](websocket_interface/subscription/realtime_kline_subscription.md)
- [实时成交明细订阅](websocket_interface/subscription/realtime_trade_subscription.md)
- [取消订阅](websocket_interface/subscription/unsubscribe.md)
- [心跳](websocket_interface/heartbeat.md)

## 免费Token获取

- [Token申请](apikey_application_cn.md)

## 使用示例,超简单上手

### PHP:

- [HTTP请求示例](./example/php/php_http_curl.php)

### Python:

- [HTTP请求示例](./example/python/http_python_example.py)
- [WebSocket请求示例](./example/python/websocket_python_example.py)

### Go:

- [HTTP请求示例](./example/go/http_go_example.go)

### Java:

- [HTTP请求示例](./example/java/HttpJavaExample.java)
- [WebSocket请求示例](./example/java/WebSocketJavaExample.java)

## FAQ

#### 1. 是实时数据吗?

是的，我们提供的行情数据均为实时。

#### 2. 能查询哪些数据?

我们提供A股、港股、美股、外汇、加密货币和商品期货的实时行情数据。新品种会陆续推出。

#### 3. 接口查询频率有哪些限制?

对于HTTP接口，免费用户每分钟可查询120次（每秒最多2次），付费用户最高每分钟可查询1200 (根据付费套餐会有所不同)。具体详情参考接口文档的[接口限制说明](https://docs.infoway.io/getting-started/api-limitation)。

## 联系我们

- 邮箱：hi@infoway.io
- [联系客服Telegram](https://t.me/infoway_StrongSickCat)

## 官网地址：

[https://infoway.io/](https://infoway.io/)


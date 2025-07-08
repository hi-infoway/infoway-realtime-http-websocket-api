> [中文](description_of__address_cn.md)

# 行情地址说明

包含HTTP以及WebSocket的URL地址说明

## HTTP接口地址

### 1、批量查询K线接口([接口文档](http_interface/quote/batch_kline.md))

- 股票K线查询接口：
  data.infoway.io/stock/batch_kline/\{klineType}/\{klineNum}/\{codes}
- 加密货币K线查询接口：
  data.infoway.io/crypto/batch_kline/\{klineType}/\{klineNum}/\{codes}
- 外汇商品期货K线查询接口：
  data.infoway.io/common/batch_kline/\{klineType}/\{klineNum}/\{codes}

### 2、批量查询成交明细接口([接口文档](http_interface/quote/batch_trade.md))

- 股票成交明细查询接口：
  data.infoway.io/stock/batch_trade/\{klineType}/\{klineNum}/\{codes}
- 加密货币成交明细查询接口：
  data.infoway.io/crypto/batch_trade/\{klineType}/\{klineNum}/\{codes}
- 外汇商品期货成交明细查询接口：
  data.infoway.io/common/batch_trade/\{klineType}/\{klineNum}/\{codes}

### 3、批量查询盘口接口([接口文档](http_interface/quote/batch_depth.md))

- 股票盘口查询接口：
  data.infoway.io/stock/batch_depth/\{klineType}/\{klineNum}/\{codes}
- 加密货币盘口查询接口：
  data.infoway.io/crypto/batch_depth/\{klineType}/\{klineNum}/\{codes}
- 外汇商品期货盘口查询接口：
  data.infoway.io/common/batch_depth/\{klineType}/\{klineNum}/\{codes}

### 4、获取产品code列表

[产品列表接口文档](http_interface/basic/query_product_list.md)

### 5、获取产品的基础信息

[产品基础信息接口文档](http_interface/basic/query_product_basic_info.md)

### 6、获取市场的交易日以及交易时间段信息

[交易时间段接口文档](http_interface/basic/market_trading_time.md)

[市场交易日接口文档](http_interface/basic/market_trading_day.md)

## Websocket请求地址

[文档地址](websocket_interface/websocket_address.md)

# 官网地址：

[https://infoway.io/](https://infoway.io/)

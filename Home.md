目前关于apikey申请和修改，请在“用户中心-API管理”页面进行相关操作。

如有开通API的需求，请发邮件到：business@utxo.com。

目前所有的API支持所有UTXO交易中的交易对，常见问题请参考FAQ。

欢迎有优秀 maker 策略交易量大的用户参与长期做市商项目。






# API Reference

## 公共API
### GET /exchange/v1/common/symbols 查询支持的所有交易对及精度
请求参数: (无)
响应数据:

| 参数名 | 是否必须 | 数据类型 | 描述       | 取值范围         |
| ------ | -------- | -------- | ---------- | ---------------- |
| Status | true     | string   | 返回状态   | success,error    |
| Msg    | true     | string   | 返回信息   | 后端处理结果信息 |
| Data   | true     | list     | 交易对信息 |                  |

Data:

| 参数名          | 是否必须 | 类型   | 描述                    |
| --------------- | -------- | ------ | ----------------------- |
| GoodsCood       | true     | string | 基础币种                |
| MarketCood      | true     | string | 计价币种                |
| GoodsPrecision  | true     | int    | 数量精度位数(0为个位)   |
| MarketPrecision | true     | int    | 价格精度位数（0为个位） |

请求示例:
```js
GET   /exchange/v1/common/symbols
```
```json
{
    "Status": "success",
    "Msg": "请求成功!",
    "Data": [
        {
            "GoodsCood": "ETH",
            "MarketCood": "BTC",
            "GoodsPrecision": 6,
            "MarketPrecision": 4
        }
    ]
}
```

## 交易API

### POST /exchange/{goodscode}/{marketcode}/submitorder **提交订单**
请求参数:

| 参数名    | 是否必须 | 类型   | 描述     | 取值范围                   |
| --------- | -------- | ------ | -------- | -------------------------- |
| price     | true     | string | 下单价格 | 不得超出该 交易对 价格精度 |
| num       | true     | string | 下单数量 | 不得超出该 交易对 数量精度 |
| ordertype | true     | string | 订单类型 | ask(卖),bid(买)            |

返回参数:

| 参数名 | 是否必须 | 类型   | 描述       | 取值范围                  |
| ------ | -------- | ------ | ---------- | ------------------------- |
| Status | true     | string | 返回状态   | success(成功),error(失败) |
| Msg    | true     | string | 返回信息   | 后端处理结果信息          |
| Data   | true     | dict   | 该订单详情 |                           |

Data:

| 参数名     | 是否必须 | 类型   | 描述               |
| ---------- | -------- | ------ | ------------------ |
| OrderId    | true     | string | 该订单订单号       |
| CreateAt   | true     | string | 该订单提交的时间戳 |
| MarketCode | true     | string | 计价币种名称       |
| GoodsCode  | true     | string | 基础币种名称       |

请求示例:
```js
POST /exchange/ETH/BTC/submitorder
{
  "price":"0.055",
  "num":"0.01",
  "ordertype":"bid"
}
```
```json
{
    "Status": "success",
    "Msg": "",
    "Data": {
        "OrderId": "9d4c9e153494448dba57acc4ca042b5a",
        "CreateAt": 1525418310,
        "MarketCode": "BTC",
        "GoodsCode": "ETH"
    }
}
```

### POST /exchange/{goodscode}/{marketcode}/submitcancel **撤销订单**
请求参数:

| 参数名  | 是否必须 | 类型   | 描述   | 默认值 | 取值范围 |
| ------- | -------- | ------ | ------ | ------ | -------- |
| orderid | true     | string | 订单号 | 无     | 无       |

返回参数:

| 参数名 | 是否必须 | 类型   | 描述     | 默认值                    |
| ------ | -------- | ------ | -------- | ------------------------- |
| Status | true     | string | 返回状态 | success(成功),error(失败) |
| Msg    | true     | string | 返回信息 | 后端处理结果信息          |
| Data   | true     | dict   | null     | null                      |

请求示例:
```js
POST /exchange/ETH/BTC/submitcancel
{
	"orderid": "c957de8a851a46479eed5ffff9cd2ae7"
}
```
```json
{
    "Status": "success",
    "Msg": "订单撤销成功",
    "Data": null
}
```
### GET /exchange/{goodscode}/{marketcode}/v1/orders/success **查询用户历史成交记录**
请求参数:

| 参数名 | 是否必须 | 类型 | 描述             | 默认值 | 取值范围 |
| ------ | -------- | ---- | ---------------- | ------ | -------- |
| size   | false    | int  | 获取交易记录条数 | 1      | [1,2000]  |

响应数据:

| 参数名 | 是否必须 | 类型   | 描述     | 取值范围         |
| ------ | -------- | ------ | -------- | ---------------- |
| Status | true     | string | 返回状态 | success, error   |
| Msg    | true     | string | 返回信息 | 后端处理结果信息 |
| Data   | true     | dict   | 订单详情 | 没有为null       |

Data:

| 参数名    | 是否必须 | 类型 | 描述         |
| --------- | -------- | ---- | ------------ |
| Total     | true     | int  | 成交记录总数 |
| OrderList | true     | list | 订单详情     |

Orderlist:

| 参数名     | 是否必须 | 类型   | 描述               |
| ---------- | -------- | ------ | ------------------ |
| CreateAt   | true     | string | 该订单提交的时间戳 |
| GoodsCode  | true     | string | 基础币种           |
| MarketCode | true     | string | 计价币种           |
| LeftNum    | true     | string | 成交数量           |
| OrderType  | true     | string | 交易类型           |
| OrderId    | true     | string | 该订单订单号       |
| Price      | true     | string | 下单价格           |
| Status     | true     | string | 成交状态           |
| Fee        | true     | string | 手续费             |
| OrderNum   | true     | string | 下单数量           |


请求示例:
```js
/*GET /exchange/ETH/BTC/v1/orders/success?size=1*/
```
```json
{
    "Status": "success",
    "Msg": "请求成功!",
    "Data": {
        "Total": 1452,
        "OrderList": [
            {
                "CreateAt": "1524908248",
                "GoodsCode": "ETH",
                "MarketCode": "BTC",
                "LeftNum": "1.000000",
                "OrderType": "买入",
                "OrderId": "93c927e67d9148ab81a5580e12b1f3cd",
                "Price": "0.0729",
                "Status": "全部成交",
                "Fee": "",
                "OrderNum": "1.000000"
            }
        ]
    }
}
```
### GET  GET /exchange/{goodscode}/{marketcode}/v1/orders/now **查看当前委托**
请求参数:

| 参数名 | 是否必须 | 类型 | 描述             | 默认值 | 取值范围 |
| ------ | -------- | ---- | ---------------- | ------ | -------- |
| size   | false    | int  | 获取交易记录条数 | 1      | [1,2000]  |

响应数据:

| 参数名 | 是否必须 | 类型   | 描述     | 取值范围         |
| ------ | -------- | ------ | -------- | ---------------- |
| Status | true     | string | 返回状态 | success, error   |
| Msg    | true     | string | 返回信息 | 后端处理结果信息 |
| Data   | true     | dict   | 订单详情 | 没有为null       |

Data:

| 参数名    | 是否必须 | 类型 | 描述         |
| --------- | -------- | ---- | ------------ |
| Total     | true     | int  | 成交记录总数 |
| OrderList | true     | list | 订单详情     |

Orderlist:

| 参数名     | 是否必须 | 类型   | 描述               |
| ---------- | -------- | ------ | ------------------ |
| CreateAt   | true     | string | 该订单提交的时间戳 |
| GoodsCode  | true     | string | 基础币种           |
| MarketCode | true     | string | 计价币种           |
| LeftNum    | true     | string | 成交数量           |
| OrderType  | true     | string | 交易类型           |
| OrderId    | true     | string | 该订单订单号       |
| Price      | true     | string | 下单价格           |
| Status     | true     | string | 成交状态           |
| Fee        | true     | string | 手续费(为空)             |
| OrderNum   | true     | string | 下单数量           |

请求示例:
```js
/*GET /exchange/ETH/BTC/v1/orders/now?size=3*/
```
```json
{
    "Status": "success",
    "Msg": "请求成功!",
    "Data": {
        "Total": 75,
        "OrderList": [
            {
                "CreateAt": "1524827824",
                "GoodsCode": "ETH",
                "MarketCode": "BTC",
                "LeftNum": "0.000000",
                "OrderType": "卖出",
                "OrderId": "7c78d9955c944c43921c96bccb2ad637",
                "Price": "0.0729",
                "Status": "未成交",
                "Fee": "",
                "OrderNum": "0.170600"
            }
        ]
    }
}
```


### GET  GET /exchange/{goodscode}/{marketcode}/v1/orders/history **查看历史委托**
请求参数:

| 参数名 | 是否必须 | 类型 | 描述             | 默认值 | 取值范围 |
| ------ | -------- | ---- | ---------------- | ------ | -------- |
| size   | false    | int  | 获取交易记录条数 | 1      | [1,2000] |

响应数据:

| 参数名 | 是否必须 | 类型   | 描述     | 取值范围         |
| ------ | -------- | ------ | -------- | ---------------- |
| Status | true     | string | 返回状态 | success, error   |
| Msg    | true     | string | 返回信息 | 后端处理结果信息 |
| Data   | true     | dict   | 订单详情 | 没有为null       |

Data:

| 参数名    | 是否必须 | 类型 | 描述         |
| --------- | -------- | ---- | ------------ |
| Total     | true     | int  | 成交记录总数 |
| OrderList | true     | list | 订单详情     |

Orderlist:

| 参数名     | 是否必须 | 类型   | 描述               |
| ---------- | -------- | ------ | ------------------ |
| CreateAt   | true     | string | 该订单提交的时间戳 |
| GoodsCode  | true     | string | 基础币种           |
| MarketCode | true     | string | 计价币种           |
| LeftNum    | true     | string | 成交数量           |
| OrderType  | true     | string | 交易类型           |
| OrderId    | true     | string | 该订单订单号       |
| Price      | true     | string | 下单价格           |
| Status     | true     | string | 成交状态           |
| Fee        | true     | string | 手续费(为空)             |
| OrderNum   | true     | string | 下单数量           |


请求示例:
```js
/*GET /exchange/ETH/BTC/v1/orders/history?size=1*/
```
```json
{
    "Status": "success",
    "Msg": "请求成功!",
    "Data": {
        "Total": 1452,
        "OrderList": [
            {
                "CreateAt": "1524908248",
                "GoodsCode": "ETH",
                "MarketCode": "BTC",
                "LeftNum": "1.000000",
                "OrderType": "买入",
                "OrderId": "93c927e67d9148ab81a5580e12b1f3cd",
                "Price": "0.0729",
                "Status": "全部成交",
                "Fee": "",
                "OrderNum": "1.000000"
            }
        ]
    }
}
```


## 用户资产API
### GET /exchange/{goodscode}/{marketcode}/balance **查询用户所有币种余额**
请求参数:无
响应数据:

| 参数名 | 是否必须 | 类型   | 描述     | 取值范围         |
| ------ | -------- | ------ | -------- | ---------------- |
| Status | true     | string | 返回状态 | success,error    |
| Msg    | true     | string | 返回信息 | 后端处理结果信息 |
| Data   | true     | list   | 用户余额 | 无资产时为null   |

Data:

| 参数名         | 是否必须 | 类型   | 描述     |
| -------------- | -------- | ------ | -------- |
| Currency       | true     | string | 币种名称 |
| AvailableAsset | true     | string | 可用余额 |
| FrozenAsset    | true     | string | 冻结余额 |

请求响应示例:
```json
{
    "Status": "success",
    "Msg": "提交成功!",
    "Data": [
        {
            "Currency": "BTC",
            "AvailableAsset": "61510.66944",
            "FrozenAsset": "66.33056"
        },
        {
            "Currency": "ETH",
            "AvailableAsset": "99921.220405",
            "FrozenAsset": "76"
        },
        {
            "Currency": "OMG",
            "AvailableAsset": "1998.994",
            "FrozenAsset": "1"
        }
    ]
}
```

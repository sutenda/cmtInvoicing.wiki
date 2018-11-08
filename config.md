订单相关接口
===========================
## 一.`获取订单列表`
#### 请求链接：`/index.php/order/getOrderList`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|
| pageIndex      | int | 当前页数 | false |
| pageSize      | int | 每页数量 | false |
|orderName |string | 订单名字| false |
|startTime |string | 开始时间 | false |
|endTime  |string | 结束时间 | false |

### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|
| page      | obj | 总数 | true |
| total   | int | 数据总条数 | true |
| result      | array | 具体数值 | true |
| orderId | string | 订单id | true |
| orderName | string | 订单名称 | true |
| datas | array | 订单购买数组 | true |
| userId | string | 用户id | true |
| count | string | 资源购买数量 | true |
| totalPrice     | string | 报价合计 | true |
| costPrice | string | 成本合计 | true |
```
javascript
{
  "retData": {
    "page": {
      "pageIndex": 1,
      "pageSize": 10,
      "total": 2
    },
    "result": [
      {
        "id": "1",
        "orderId": "OC12312313",
        "orderName": "test",
        "datas": null,
        "createTime": "2017-04-04 00:39:42",
        "userId": "1",
        "count": "11",
        "totalPrice": "23333.00",
        "costPrice": "4444.00"
      },
      {
        "id": "2",
        "orderId": "OC33423432",
        "orderName": "edd",
        "datas": null,
        "createTime": "2017-03-15 00:40:07",
        "userId": "1",
        "count": "22",
        "totalPrice": "74432.00",
        "costPrice": "55344.00"
      }
    ]
  },
  "retCode": 1,
  "retMsg": "成功",
  "pages": ""
}
```

## 二.`加入购物清单`(在common.js里有方法buyResource，可直接调用)
#### 请求链接：`/index.php/order/setShopsList`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|
| resourceId | int | 资源id | true |
| supplierId      | int | 供应商id | true |
| contactId | int | 联系人id | true |


### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|
| count | string | 购物订单数量 | true |


```
javascript
{
  "retData": {
    "count": 2
  },
  "retCode": 1,
  "retMsg": "成功",
  "pages": ""
}
```

## 三.`删除订单`
#### 请求链接：`/index.php/order/deleteOrder`
#### 请求方法：`post`
### 请求参数
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|
| id | string | 订单id | true |


### 返回参数
#### 返回格式: `json`
#### 参数说明
| 字段名    |  字段类型| 字段说明 |  是否必填 |
| -------- |:-------:| -----:| -----:|


```
javascript
{
    "retData": 2,
    "retCode": 1,
    "retMsg": "成功",
    "pages": ""
}
```
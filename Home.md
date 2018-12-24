- [1、前言](#qianyan)
- [2、接口协议](#apihttp)
    - [2.1、服务器地址](#url)
    - [2.2、通信协议与约定](#http)
    - [2.3、加密方式](#md5way)
- [3、订单接口](#orderapi)
  - [3.1、生成订单](#create)

# <a id="qianyan" style="color:#000">1、前言</a>

您的secret_key是：5edfa00e17B74313a6E85Eb55Ce61Ead
您的merchant_id是：868404
# <a id="apihttp" style="color:#000">2、接口协议</a>

## <a id="url" style="color:#000">2.1、服务器地址</a>
## <a id="http" style="color:#000">2.2、通信协议与约定</a>
- 使用 http协议，数据提交统一为 post 提交，中文字符及换行用Unicode(UTF-8)编码。
- 请求数据的格式可为以下两种：
  - oapplication/x-www-form-urlencoded，例如：name=zhangSan&sex=1
  - oapplication/json，例如：{ "name": "zhangSan", "sex": "1" }
- 返回数据格式均为application/json
- 所有关于金额的部分是以元为单位。

## <a id="orderapi" style="color:#000">2.3、加密方式</a>

签名使用32位[小写]md5，您的secret_key是：5edfa00e17B74313a6E85Eb55Ce61Ead，具体使用方法将会在**请求支付接口**和**异步通知接口**的示例中说明。

# <a id="orderapi" style="color:#000">3、订单接口</a>

## <a id="create" style="color:#000"> 3.1、生成订单接口</a>
**简要描述：** 

- 订单创建接口

**请求URL：** 
- ` http://xx.com//addons/pay/api/create `
  
**请求方式：**
- POST 

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|money |是  |int |订单金额 |
|format |是  |string | 默认为表单模式。form：表单模式；json：返回json结构 |
|goodsName     |否  |string |商品名称|
|paytype|否|string|支付类型。支付宝、微信等，默认值支付宝|
|notifyURL|否|string|支付成功后系统会对该地址发起回调，通知支付成功的消息|
|returnURL|否|string|成功成功后系统会跳转页面到该地址|
|pub|是|tring|公钥|
|sign|是|string|签名|

 **返回示例:**

```json
  {
    "error_code": 0,
    "data": {
      "uid": "1",
      "username": "12154545",
      "name": "吴系挂",
      "groupid": 2 ,
      "reg_time": "1436864169",
      "last_login_time": "0",
    }
  }
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|groupid |int   |用户组id，1：超级管理员；2：普通用户  |

 **备注** 

- **format:** 如果是`from`模式充值用户在支付系统页面支付，支付成功后返回接入平台。
- **sign:** 生成规则`md5(md5(money+merchantOrderId+paytype+notifyURL+returnURL)+secretKey)`





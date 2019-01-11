- [1、前言](#qianyan)
- [2、接口协议](#apihttp)
    - [2.1、服务器地址](#url)
    - [2.2、通信协议与约定](#http)
    - [2.3、加密方式](#md5way)
- [3、订单接口](#orderapi)
  - [3.1、生成订单](#create)
  - [3.2、支付成功异步回调](#oknir)
  - [3.3、支付成功跳转商户站点](#returnurl)
  - [3.4、订单查询](#getorder)

# <a id="qianyan" >1、前言</a>

在商户后台**秘钥管理**设置接入网站信息

您的商户号(pub)是：`082e0a727f66a1d354a6f40db6a36f65`
您的秘钥(secretkey)是：`$2y$10$csaQSCeZTW2yUUq8uvFaVeTL7VdNrjnrc0ZKM5h87J9bg4ntPJSm6`

# <a id="apihttp" >2、接口协议</a>

## <a id="url" >2.1、服务器地址</a>
  - IP:156.236.65.99
  - 接口地址:pay.sfapay.com
## <a id="http">2.2、通信协议与约定</a>
- 使用 http协议，数据提交统一为 post 提交，中文字符及换行用Unicode(UTF-8)编码。
- 请求数据的格式可为以下两种：
  - oapplication/x-www-form-urlencoded，例如：name=zhangSan&sex=1
  - oapplication/json，例如：{ "name": "zhangSan", "sex": "1" }
- 返回数据格式均为application/json
- 所有关于金额的部分是以元为单位。

## <a id="orderapi">2.3、加密方式</a>

签名使用32位[小写]md5，您的secretkey是：`$2y$10$csaQSCeZTW2yUUq8uvFaVeTL7VdNrjnrc0ZKM5h87J9bg4ntPJSm6`，具体使用方法将会在**请求支付接口**和**异步通知接口**的示例中说明。

# <a id="orderapi">3、订单接口</a>

## <a id="create"> 3.1、生成订单接口</a>
**简要描述：** 

- 订单创建接口

**请求URL：** 
- ` http://pay.sfapay.com/addons/pay/api/create `
  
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
|returnURL|否|string|成功后系统会跳转页面到该地址|
|pub|是|string|商户号|
|sign|是|string|签名|

 **返回示例:**

```json
  {
    "order_id":83,
    "out_order_id":"2018123016574814502",
    "price":"1.00",
    "realprice":"1.00",
    "type":"alipay",
    "img":"data:image\/png;base64,iVBORw0KGgoAAAANSUhEUgAAASwAAAEsCAIAAAD...."
  }
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|order_id |string|系统订单号(支付平台产生的订单号)|
|out_order_id|string|商户订单号(提交的订单号)|
|price|int|订单提交金额|
|realprice|float|用户支付金额(用户必须支付同等金额否则不能自动回调)|
|img|string|支付二维码图片(base64转码)|

 **备注** 

- **format:** 如果是`from`模式充值用户在支付系统页面支付，支付成功后返回接入平台。
- **sign:** 生成规则`md5(md5(money+merchantOrderId+paytype+notifyURL+returnURL)+secretKey)`
  
**<span style="color:red">注意</span>**

- <span style="color:red">md5生成小写字母</span>
- <span style="color:red">`realprice`此金额是用户支付的真实金额，和订单金额可能不相同，入款(加分)此金额为准</span>
- <span style="color:red">`notifyURL`:异步支付地址如果错误或者不填写则不能自动到账</span>
- <span style="color:red">`returnURL`:用户支付完成跳转此地址。为空则不跳转(停留支付页面)</span>


## <a id="create"> 3.2、支付成功异步回调</a>

**简要描述：** 

- 用户支付成功，异步回调支付信息
  
**请求方式：**
- POST 

**参数：** 

|参数名|类型|说明|
|:---- |:----- |-----   |
|orderNo|string |系统订单号|
|merchantOrderNo|string | (商户)订单号 |
|price   |int |订单金额|
|realprice|float|用户支付金额|
|money|float|商户收款金额(去掉手续)|
|paytype|string|支付类型|
|paytime|string|支付时间|
|sign|string|签名|

 **备注** 
- **sign:** 生成规则`md5(md5(orderNo+merchantOrderNo+price+realprice+money+paytype+paytime)+secretKey)`

**<span style="color:red">注意</span>**
- <span style="color:red">md5生成小写字母</span>
- <span style="color:red">`realprice`此金额是用户支付的真实金额，和订单金额可能不相同，入款(加分)此金额为准</span>
- <span style="color:red">验证已完成订单切勿重复加分(同一订单可能回调多次)。</span>


## <a id="returnurl">3.3、支付成功跳转商户站点</a>

**简要描述：** 
- 用户支付成功，返回商户网站指定地址
  
**请求方式：**
- GET

**参数：** 

|参数名|类型|说明|
|:---- |:----- |-----   |
|orderNo|string |系统订单号|
|out_order_id|string | (商户)订单号 |
|sign|string|签名|

 **备注** 
- **sign:** 生成规则`md5(md5(orderNo+out_order_id)+secretKey)`


## <a id="getorder">3.4、订单查询<a>

**请求URL：** 
- ` http://pay.sfapay.com/addons/pay/api/query `
  
**请求方式：**
- POST 

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|out_order_id |是  |string |商户订单号|
|sign|是|string|签名|


 **返回示例:**

```json
 {
  "code":1,
  "msg":"查询成功",
  "data":{
    "order_id":84,
    "out_order_id":"2018123017505236827",
    "price":"11.00",
    "realprice":"11.00",
    "type":"alipay",
    "scharge":"0.0880",
    "money":"10.9120",
    "paytime":1546163468,
    "status":"settled"
    },
}
```

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|order_id |string|系统订单号(支付平台产生的订单号)|
|out_order_id|string|商户订单号(提交的订单号)|
|price|int|订单提交金额|
|realprice|float|用户支付金额(用户必须支付同等金额否则不能自动回调)|
|type|string|支付方式(alipay:支付宝，wechat：微信)|
|scharge|float|手续费|
|money|float|商户收款金额(去掉手续费)|
|paytime|string|用户付款时间|
|status|string|状态(inprogress:进行中；expired:过期;paid: 已支付,未通知,unsettled:通知失败,settled:支付成功)|


**备注** 
- **sign:** 生成规则`md5(md5(out_order_id)+secretKey)`

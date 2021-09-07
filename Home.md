# 云川区块链云系统API文档

## 目录
### 一、 术语说明	
### 二、 创建存证Json信息	
### 2.1输入参数说明	
### 2.1.1文字	
### 2.1.2 图片或视频	
### 2.2输出参数说明	
### 三、 图片或者视频文件上传	
### 3.2输出参数说明	
### 四、 获取存证信息	
### 4.1输入参数说明	
### 请求实例：	
### 4.2输出参数说明	
### 五、 创建溯源Json信息
### 5.1输入参数说明
### 六、 查询溯源Json信息
### 6.1输入参数说明
### 请求实例：
### 6.2输出参数说明
### 七、 本地文件计算HASH	
### 八、 错误码定义	


## 一、术语说明
账户号：account

私钥：secretkey

以上信息，通过申请，系统会分配开发者。

## 二、创建存证Json信息
请求URL：http://ip:port/apigateway/blockchain-generic/TraceabilityController/saveData
请求方式：POST
### 2.1输入参数说明
参数		类型		是否必须		描述

account		字符串		是		账户号

evidencedata		字符串		是		Json数据，大小<10K

sign		字符串		是		MD5(secretkey)32位小写


evidencedata中json数据格式，举例如下：
### 2.1.1文字
{

	"from" : "userA",

	"fromid" : "110110200011220101",

	"to" : "userB",

	"toid" : "110110200211010202",

	"amount" : "1000.00元",

	.......

}

其中 from：转出用户姓名，fromid：转出用户身份证，to：转入用户姓名，toid：转入用户身份证，amount：金额。其余信息可自定义。
请求案例：

{

	"account": "",

	"evidencedata": {

		"from": "userA",

		"fromid": "110110200011220101",

		"to": "userB",

		"toid": "110110200211010202",

		"amount": "1000.00元",

	},

	"sign": "",

}

### 2.1.2 图片或视频

{

"filesize" : "234234字节",

"fileurl":"http://tcloud.tjdami.com:32223/uploadfile/1592793354506.jpg",

.......

}

其中 filesize原始文件大小,filehash：文件hash ,fileurl，文件的上传地址,其余信息可自定义
### 2.2输出参数说明

成功：

{

  "code": 0,

  "message": "成功",

  "value": "JH001L2RR2J6XBD2"

}

其中：value:该数据在区块链上的唯一编号；

失败：

{

"code": 10034,

"msg":"请求参数为空"

"value":null

}

或

{

"code": 10035,

"msg":"认证错误，appKey不存在"

"value":null

}

或

{

"code": 10036,

"msg":"认证错误，验证客户端签名失败"

"value":null

}

或

{

"code": 10037,

"msg":"没有查询到该证据"

"value":null

}

或

{

"code": 10038,

"msg":"上传次数超限"

"value":null

}

或

{

"code": -1,

"msg": "系统异常",

"data": null

}

## 三、图片或者视频文件上传

上传文件服务：http://ip:port/apigateway/upload/upload

输入参数：文件二进制流file

返回参数：文件http路径


请求URL：http://ip:port/apigateway/blockchain-generic/TraceabilityController/savefile
请求方式：POST
### 3.1输入参数说明

参数		类型		是否必须		描述

account		字符串		是		账户号

evidencedata		字符串		是		Json数据，大小<10K

sign		字符串		是		MD5(secretkey)32位小写


其中evidencedata报文例如下:
{"fileurl":"文件http路径"}

请求案例：

{

	"account": "",

	"evidencedata": {

		"fileurl": "http://234lasflxxxxxx.jpg"

	},

	"sign": "",

}


### 3.2输出参数说明
成功：

{

"code": 0,

"message":"success",

"value": "xcvxcvgdfsdg"

}

返回上传唯一链标识；
失败：

{

"code": 10034,

"msg":"请求参数为空",

"data":null

}

或

{

"code": 10035,

"msg":"认证错误，appKey不存在",

"data":null

}

或

{

"code": 10036,

"msg":"认证错误，验证客户端签名失败",

"data":null

}

或

{

"code": -1,

"msg": "系统异常",

"value": null

}

## 四、获取存证信息
请求URL：http://ip:port/apigateway/blockchain-generic/TraceabilityController/findData
请求方式：POST
### 4.1输入参数说明
 参数		类型		是否必须		描述

idhash		字符串		是		唯一链标识
请求实例：

{

		"idhash": "JH001L2RR2J6XBD2"

}

### 4.2输出参数说明

成功：

{

  "code": 0,

  "message": "成功",

  "value": {

    "blockHeight": 1,

    "work_hash": "JH001L2RR2J6XBD2",

    "work_json": {

      "filename": "tjdami.png",

      "filesize": "4111111111"

    }

  }

}

返回证据相关的参数(work_json)以及唯一链标识(work_hash)；

失败：
{

"code": 10034,

"msg":"请求参数为空",

"data":null

}

或

{

"code": 10035,

"msg":"认证错误，appKey不存在",

"data":null

}

或

{

"code": 10036,

"msg":"认证错误，验证客户端签名失败",

"data":null

}

或

{

"code": 10037,

"msg":"没有查询到该证据",

"value":null

}

或

{
"code": 10039,

"msg":"文件有改动风险",

"value":null

}

或

{

"code": -1,

"msg": "系统异常",

"value": null

}

## 五、创建溯源Json信息

请求URL：http://ip:port/apigateway/blockchain-generic/sourceController/saveData
请求方式：POST

### 5.1输入参数说明
参数		类型		是否必须		描述
account		字符串		是		账户号

evidencedata		字符串		是		Json数据，大小<10K

idhash		字符串		否		溯源码（首次上传不需要传）

sign		字符串		是		MD5(secretkey)32位小写


evidencedata中json数据格式，举例如下：

{

"from" : "userA",

"fromid" : "110110200011220101",

.......

}

请求事例：

{

	"account": "15028597035",

	"evidencedata":

	{

		"fileu1213rl123":"http://tcloud.tjdami.com:32223/uploadfile/1593662333733.png",

		"key1":"6666666","key2":"lajfllkjksadjfk"
	},

	"idhash": "RVPKXBLXULERLV1A",

	"sign": "a63e9a18cb2020324033750bbd97fe49"

}

## 六、查询溯源Json信息

请求URL：http://ip:port/apigateway/blockchain-generic/sourceController/findData
请求方式：POST

### 6.1输入参数说明
 参数		类型		是否必须		描述

idhash		字符串		是		唯一链标识

请求实例：
{
		"idhash": "JH001L2RR2J6XBD2"

}

### 6.2输出参数说明

成功：

{

  "code": 0,

  "message": "成功",

  "value": {

    "array": [

      {

        "work_hash": "RVPKXBLXULERLV1A",

        "work_json": {

          "key1": "6666666",

          "fileu1213rl123": "http://tcloud.tjdami.com:32223/uploadfile/1593662333733.png"

        }

      },

      {

        "work_hash": "RVPKXBLXULERLV1A",

        "work_json": {

          "key1": "6666666",

          "fileu1213rl123": "http://tcloud.tjdami.com:32223/uploadfile/1593662333733.png",

          "key2": "lajfllkjksadjfk"

        }

      }

    ],

    "blockheight": 8

  }

}


返回证据相关的参数(work_json)以及唯一链标识(work_hash)；

失败：
{

"code": 10034,

"msg":"请求参数为空",

"data":null

}

或

{

"code": 10035,

"msg":"认证错误，appKey不存在",

"data":null

}

或

{

"code": 10036,

"msg":"认证错误，验证客户端签名失败",

"data":null

}

或

{

"code": 10037,

"msg":"没有查询到该证据",

"value":null

}

或

{

"code": -1,

"msg": "系统异常",

"value": null

}

## 七、本地文件计算HASH
Java版算法库，定义如下：

支持“MD5”
开发人员可以在网上自行下载jar包org.apache.shiro.crypto.hash.Md5Hash;
对私钥加密：
String sign= new Md5Hash(“你的私钥”).toString();
输出HASH值16进制字符串；

## 八、错误码定义
错误码		错误码定义

0		SUCCESS

-1		系统异常

10034		请求参数为空

10035		认证错误，appKey不存在

10036		认证错误，验证客户端签名失败

10037		没有查询到该证据

10038		上传次数超限

10039		文件有改动风险



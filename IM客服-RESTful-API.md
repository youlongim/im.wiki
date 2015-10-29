
#状态码：
* 200: 成功
* 202: 已接受
* 400: 错误请求
* 401: 未授权
* 403: 拒绝访问
* 404: 不存在
* 408: 请求超时
* 500: 服务内部错误
* 503: 服务不可用

#服务端
##Header
```
Content-Type:application/json
Tenant-Id:123
AppKey:
```

##设置
###查看自动消息
* _Path:_ [/cs/set]()
* _Method:_ GET
* _Result:_
```java
{
  "automsgset": "自动消息设置"
}
```

###修改自动消息
* _Path:_ [/cs/set]()
* _Method:_ PUT
* _Body:_
```java
{
  "automsgset": "自动消息设置" //格式客户端定义（xml或json...）
}
```

##客服
###添加客服
* _Path:_ [/cs]()
* _Method:_ POST
* _Body:_
```java
{
  "nick_name": "昵称",
  "role": 0, // (optional) 客服角色 0 普通客服， 1 客服管理员
  "access_max": 10, // (optional) 最大接入数
}
```
* _Result:_
```java
{
  "cspid": 123 // 客服人员id
}
```

###查看客服信息
* _Path:_ [/cs/{cspid}]()
* _Method:_ GET
* _Result:_
```java
{
  "cspid": 123,
  "nick_name": "昵称",
  "role": 0, 
  "access_max": 10 //最大接入数
}
```

###修改客服
* _Path:_ [/cs/{cspid}]()
* _Method:_ PATCH
* _Body:_
```java
{
  "nick_name": "昵称", // (optional) 
  "access_max": 10, // (optional) 最大接入数
}
```

###删除客服
* _Path:_ [/cs/{cspid1, cspid2...}]()
* _Method:_ DELETE

###查看客服列表
* _Path:_ [/cs]()
* _Method:_ GET
* _Result:_
```java
[{
  "cspid": 123,
  "nick_name": "昵称",
  "role": 0
}]
```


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
###查看客服设置
* _Path:_ [/cs/settings]()
* _Method:_ GET
* _Result:_
```java
{
  "automsg": "自动消息设置"
}
```

###修改客服设置
* _Path:_ [/cs/settings]()
* _Method:_ PUT
* _Body:_
```java
{
  "automsg": "自动消息设置" //格式客户端定义（xml或json...）
}
```

##客服
###添加客服
* _Path:_ [/cs/staffs]()
* _Method:_ POST
* _Body:_
```java
{
  "nickname": "昵称",
  "password": "密码",
  "role": 0, // (optional) 客服角色 0 普通客服， 1 客服管理员
  "access_max": 10, // (optional) 最大接入数
}
```
* _Result:_
```java
{
  "id": 123 // 客服人员id
}
```

###查看客服信息
* _Path:_ [/cs/staffs/{id}]()
* _Method:_ GET
* _Result:_
```java
{
  "id": 123,
  "nickname": "昵称",
  "role": 0, 
  "access_max": 10 //最大接入数
}
```

###修改客服
* _Path:_ [/cs/staffs/{id}]()
* _Method:_ PUT
* _Body:_
```java
{
  "nickname": "昵称", // (optional) 
  "access_max": 10, // (optional) 最大接入数
}
```

###删除客服
* _Path:_ [/cs/staffs/{id1, id2...}]()
* _Method:_ DELETE

###查看客服列表
* _Path:_ [/cs/staffs]()
* _Method:_ GET
* _Result:_
```java
[{
  "id": 123,
  "nickname": "昵称",
  "role": 0
}]
```


#客户端
##Header
```
Content-Type:application/json
Tenant-Id:123
Access-Token: 访问令牌
Sign: 签名验证
```

##客服
###查看客服列表
* _Path:_ [/cs/staffs]()
* _Method:_ GET
* _Result:_
```java
[{
  "id": 123,
  "nickname": "昵称",
  "role": 0
}]
```

###查看客服信息
* _Path:_ [/cs/staffs/{id}]()
* _Method:_ GET
* _Result:_
```java
{
  "id": 123,
  "nickname": "昵称",
  "role": 0, 
  "access_max": 10 //最大接入数
}
```

###修改客服信息
* _Path:_ [/cs/staffs/{id}]()
* _Method:_ PUT
* _Body:_
```java
{
  "nickname": "昵称", // (optional) 
  "access_max": 10, // (optional) 最大接入数
}
```

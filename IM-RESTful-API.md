内测地址： (HTTP) 125.77.22.103:80/social/apis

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

##用户
###创建用户
* _Path:_ [/users]()
* _Method:_ POST
* _Body:_
```java
{
  "nickname": "昵称", // (optional)
  "avatar": "", // (optional)
}
```
* _Result:_
```java
{
  "uid": 123, // 用户id
}
```

###生成token
* _Path:_ [/users/{uid}/token]()
* _Method:_ POST
* _Result_:_
```java
{
  "access_token": "访问令牌",
  "access_secret": "",
  "expires_in": 604800 // 有效期（秒)
}
```

##好友
###查询好友列表
* _Path:_ [/users/{uid}/friends]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123, // 用户id
  "frd_type": 0 // 好友类型 0 普通好友， 1 黑名单
}]
```

###添加好友
* _Path:_ [/users/{uid}/friends/{uid}]()
* _Method:_ PUT
* _Body:_
```java
{
  "frd_type": 0 // 好友类型 0 普通好友， 1 黑名单
}
```

###删除好友
* _Path:_ [/users/{uid}/friends/{uid1, uid2...}]()
* _Method:_ DELETE

##群组

###创建群组
* _Path:_ [/groups]()
* _Method:_ POST
* _Body:_
```java
{
  "owner": 123,
  "name": "群名称", // (optional)
  "desc": "群描述", // (optional)
}
```
* _Result:_
```java
{
  "gid": 123, // 群id
}
```

###删除群组
* _Path:_ [/groups/{gid}]()
* _Method:_ Delete

###查询群成员列表
* _Path:_ [/groups/{gid}/members?offset=0&limit=10]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123,
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###添加群成员
* _Path:_ [/groups/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ PUT

###删除群成员
* _Path:_ [/groups/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ DELETE


##消息
###发送消息
* _Path:_ [/chat/{ctype}/{cid}/users/{uid1, uid2 ...}]()
* _Method:_ POST
* _Body:_
```java
{
  "content_type": "消息内容类型", // (optional)
  "content": "消息内容", // (optional)
}
```

###广播消息
* _Path:_ [/broadcast/{ctype}/{cid}]()
* _Method:_ POST
* _Body:_
```java
{
  "content_type": "消息内容类型", // (optional)
  "content": "消息内容", // (optional)
}
```

#客户端
##Header
```
Content-Type:application/json
Tenant-Id:123
Access-Token: 访问令牌
Sign: 签名验证
```

##群组
###创建群组
* _Path:_ [/groups]()
* _Method:_ POST
* _Body:_
```java
{
  "name": "群名称",
  "desc": "群描述"  // (optional)
}
```
* _Result:_
```java
{
  "gid": 123, // 群id
}
```

###获取群列表
* _Path:_ [/groups]()
* _Method:_ GET
* _Result:_
```java
[{
  "gid": 123,
  "name": "群名称",
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###删除群组
* _Path:_ [/groups/{gid}]()
* _Method:_ Delete

###查询群资料
* _Path:_ [/groups/{gid1, gid2 ...}]()
* _Method:_ GET
* _Result:_
```java
[{
  "gid": 123,
  "name": "群名称",
  "desc": "群描述"
}]
```

###修改群资料
* _Path:_ [/groups/{gid}]()
* _Method:_ PATCH
* _Body:_
```java
{
  "name": "群名称", // (optional)
  "desc": "群描述"  // (optional)
}
```

###查询群成员列表
* _Path:_ [/groups/{gid}/members?offset=0&limit=10]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123,
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###添加群成员/邀请加入/同意申请加入
* _Path:_ [/groups/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ PUT
* _Result:_ `200:添加成功 202:等待用户接受邀请`

###申请加入群/接受邀请加入群
* _Path:_ [/groups/{gid}]()
* _Method:_ PUT
* _Result:_ `200:加入成功 202:等待管理员同意申请`

###删除群成员
* _Path:_ [/groups/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ DELETE

###设置群成员权限
* _Path:_ [/groups/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ PATCH
* _Body:_
```java
{
  "role": 1, // 0 普通成员 1 管理员 2 群主
}
```


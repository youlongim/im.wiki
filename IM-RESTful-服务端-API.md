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
  "password": "密码",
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
* _Result_:
```java
{
  "access_token": "访问令牌",
  "access_secret": "",
  "expires_in": 604800 // 有效期（秒)
}
```

###获取token sign
* _Path:_ [/users/{uid}/token/{access_token}]()
* _Method:_ GET
* _Result_:
```java
{
  "token_sign": "使用access_secret对token做HMAC_MD5计算"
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

###获取用户的群(普通群、讨论组)列表
* _Path:_ [/users/{uid}/groups]()
* _Method: _ GET
* _Result:
```java
[{
  "gid":123,
  "gtype":1024,
  "name":"群名称",
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###创建群组
* _Path:_ [/groups/{gtype}]()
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
* _Path:_ [/groups/{gtype}/{gid}]()
* _Method:_ Delete

###查询群成员列表
* _Path:_ [/groups/{gtype}/{gid}/members?offset=0&limit=10]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123,
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###获取群成员信息
* _Path:_ [/groups/{gtype}/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123,
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

###添加群成员
* _Path:_ [/groups/{gtype}/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ PUT

###删除群成员
* _Path:_ [/groups/{gtype}/{gid}/members/{uid1,uid2 ...}]()
* _Method:_ DELETE


##消息
###发送系统消息,发客服消息
* _Path:_ [/chat/{ctype}/{cid}/users/{uid1, uid2 ...}]() //系统消息(cid:0 其他， cid:1 好友 cid:2 群组），客服发消息 cid为服务号id，ctype指的是系统消息，还是客服消息
* _Path:_ [/multichat/groups/{gtype}/{gid}]()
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

###群内禁言
* _Path:_ [/groups/{gtype}/{gid}/banSpeech/{uid1, uid2...}]()
* _Method:_ PUT
* _Body:_
```java
{
  "forbid": 0 // 是否禁言 0 不禁言， 1 禁言
}
```

###强踢
* _Path:_ [/users/{uid}/kick]()
* _Method:_ POST
* _Body:_
```java
{ 
   "reason_code":100,   //被踢原因code
   "reason_message":""  //被踢具体原因
}
```
###获取用户在群聊某段时间内的发消息条数
* _Path:_ [/chat/{uid}/{gid}/{ctype}]()
* _Method:_ POST
* _Body:_
```java
 {
  "start_time": 1458790714,
  "end_time": 1468754521,
  "groups":[
     {"gid":21157,"ctype":4096},
     {"gid":46746,"ctype":4097}
   ]
}
```
* _Result:_
```java
{
  "count": 20
}
```
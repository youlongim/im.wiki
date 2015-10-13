#群组

##创建群组
* _Path:_ [/group]()
* _Method:_ POST
* _Body:_
```java
{
  "name": "群名称",
  "desc": "群描述"
}
```
* _Result:_
```java
{
  "gid": 123, // 群id
}
```

##删除群组
* _Path:_ [/group/{gid}]()
* _Method:_ Delete

##查询群资料
* _Path:_ [/group/{gid1, gid2 ...}]()
* _Method:_ GET
* _Result:_
```java
[{
  "gid": 123,
  "name": "群名称",
  "desc": "群描述"
}]
```

##修改群资料
* _Path:_ [/group/{gid}]()
* _Method:_ PATCH
* _Body:_
```java
{
  "name": "群名称",
  "desc": "群描述"
}
```

##查询群成员列表
* _Path:_ [/group/{gid}/member?offset=0&limit=10]()
* _Method:_ GET
* _Result:_
```java
[{
  "uid": 123,
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```

##添加群成员
* _Path:_ [/group/{gid}/member/{uid1,uid2 ...}]()
* _Method:_ PUT

##删除群成员
* _Path:_ [/group/{gid}/member/{uid1,uid2 ...}]()
* _Method:_ DELETE

##设置群成员权限
* _Path:_ [/group/{gid}/member/{uid1,uid2 ...}]()
* _Method:_ PATCH
* _Body:_
```java
{
  "role": 1, // 0 普通成员 1 管理员 2 群主
}
```

##获取用户的群列表
* _Path:_ [/{uid}/group]()
* _Method:_ GET
* _Result:_
```java
[{
  "gid": 123,
  "name": "群名称",
  "role": 0, // 0 普通成员 1 管理员 2 群主
}]
```
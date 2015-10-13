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

##删除群组
* _Path:_ [/group/{gid}]()
* _Method:_ Delete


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

##添加群成员
* _Path:_ [/group/{gid}/member/{uid1,uid2 ...}]()
* _Method:_ PUT

##删除群成员
* _Path:_ [/group/{gid}/member/{uid1,uid2 ...}]()
* _Method:_ DELETE



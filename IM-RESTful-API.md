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
* _Response:_
```java
{
  "gid": 123, // 群id
}
```

##查询群资料
* _Path:_ [/group/{gid1, gid2 ...}]()
* _Method:_ GET
* _Response:_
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


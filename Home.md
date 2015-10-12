Welcome to the im wiki!

#群组

##创建群组
* Path: /group  
* Method: POST  
* Body:   
```java
{
  "name": name, //群名称
  "desc": desc, //群描述
}
```
* Response
```java
{
  "gid": gid, // 群id
}
```

##删除群组
* Path: /group/{gid}
* Method: Delete



    

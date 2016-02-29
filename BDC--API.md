#状态码code

#API
##Header
```
Content-Type:application/json
```

##用户
###注册
* _Path:_ [/users/register]()
* _Method:_ POST
* _Body:_
```java
{
  "username":"用户名",
  "password": "密码"
}
```
* _Result:_
```java
{
  "code":"状态码"，
  "message":"状态说明",
   "data":{
        uid:123 //用户id
    }
}
```


###登录
* _Path:_ [/users/login]()
* _Method:_ POST
* _Body:_
```java
{
  "username":"用户名",
  "password": "密码"
}
```
* _Result:_
```java
{
  "code":"状态码"，
  "message":"状态说明"
}
```

###修改密码
* _Path:_ [/users/updatePwd]()
* _Method:_ PUT
* _Body:_
```java
{
  "username":"用户名",
  "oldpwd": "旧密码"，
  "newpwd":"新密码"
}
```
* _Result:_
```java
{
  "code":"状态码"，
  "message":"状态说明"
}
```
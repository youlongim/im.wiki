内测地址： (HTTP) 125.77.22.103:80/social/api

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

#客户端
##Header
```
Content-Type:application/json
Tenant-Id:123
Access-Token: 访问令牌
Sign: 签名验证
```

## 登陆
### 认证并生成token
* _Path:_ [/token]()
* _Method:_ POST
* _Body:_
```java
{
  "methods":"password", // 密码认证
  "password": {
     "uid": 123,
     "password": "" // md5(password + "ylim")
  }
}
```
* _Result:_
```java
{
  "access_token": "访问令牌",
  "access_secret": "",
  "expires_in": 604800 // 有效期（秒)
}
```

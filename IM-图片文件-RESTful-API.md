内测地址： (HTTP) 125.77.22.103:80/store/api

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

##Header
```
Tenant-Id:123
Access-Token: 访问令牌
Sign: 签名验证
```

###获取图片信息
* _Path:_ [/picture/{image file md5 value}]()
* _Method:_ HEAD
* _Response:_
```java
{
  "update_time":12345 // 更新时间
}
```

###上传图片
* _Path:_ [/picture/{image file md5 value}]()
* _Content-Type:_ [image/jpeg]()
* _Content-Length_: 1234
* _Method:_ PUT
* _Body:_ [bytes of object data]


###获取图片 
* _Path:_ [/picture/{image file md5 value}]()
* _Method:_ GET
* _Response:_ [bytes of object data]


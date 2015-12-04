内测地址： (HTTP) 125.77.22.103:8080/store/api

#状态码：
* 200: 成功
* 201: 已创建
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

##文件

###获取文件信息
* _Path:_ [/file/{file md5 value}]()
* _Method:_ HEAD
* _Response:_

###上传文件
* _Path:_ [/file/{file md5 value}]()
* _Content-Type:_ [image/jpeg, audio/amr]()
* _Content-Length_: 1234
* _Method:_ PUT
* _Body:_ [bytes of object data]


###下载文件 
* _Path:_ [/file/{file md5 value}]()
* _Method:_ GET
* _Response:_ [bytes of object data]


##图片

###上传图片
* _Path:_ [/picture/{原图md5值}?thumb_size=100]() `(客户端根据原图大小判断是否需要生成缩略图，如果需要，填写缩图尺寸，否则不填不生成)`
* _Content-Type:_ [image/jpeg, image/png, image/gif]()
* _Content-Length_: 1234
* _Method:_ PUT
* _Body:_ [bytes of object data]
* _Result:_
```java
{
  "thumbnail": true //true生成缩略图成功 false 生成缩略图失败
}
```
###获取原图信息
* _Path:_ [/picture/{原图md5值}]()
* _Method:_ HEAD
* _Response:_

###下载原图
* _Path:_ [/picture/{原图md5值}]()
* _Method:_ GET
* _Response:_ [bytes of object data]

###获取缩略图信息
* _Path:_ [/thumbnail/{原图md5值}]()
* _Method:_ HEAD
* _Response:_

###下载缩略图
* _Path:_ [/thumbnail/{原图md5值}]()
* _Method:_ GET
* _Response:_ [bytes of object data]


#消息格式
```java
Byte Order: BIG ENDIAN

struct Header {
  uint16_t flag; // 标识 (=1010)
  uint16_t ver;  // 版本 (=0)
  uint32_t body_size; // 包体大小
}

// 操作方式
enum OP {
  OP_NOOP             = 0;
  OP_REQUEST          = 1;  // 请求
  OP_RESPONSE         = 2;  // 响应
  OP_HEARTBEAT        = 3;  // 收到心跳包，需要返回OP_NOOP
}

enum Errors {
  EC_PARSE_ERROR       = -1;
  EC_INVALID_REQUEST   = -2;
  EC_METHOD_NOT_FOUND  = -3;
  EC_INVALID_PARAMS    = -4;
  EC_INTERNAL_ERROR    = -5;
  EC_NO_PERMISSION     = -6;
  EC_REQUEST_TIMEOUT   = -7;
  EC_APPLICATION_ERROR = -8;
  EC_TRANSPORT_ERROR   = -9;
}

message Body {
  required OP       operator            = 1;
  optional sint32   cmd_id              = 2;
  optional uint32   seq                 = 3; // 序号为0，表示通知，不返回响应结果
  optional uint32   expired_msec        = 4;
  optional bytes    data                = 10;
  optional sint32   err_code            = 20;
  optional string   err_msg             = 21;
}
```

#客户端接口

##Customer Service Server
###CmdID
```java
enum CmdID {
 CmdID_AccessCustomerService                   = 0x30001; //接入客服
 CmdID_CloseCustomerService                    = 0x30002; //关闭客服
 CmdID_TransferCustomerService                 = 0x30003;//客服转接  
 CmdID_ConsultingList                          = 0x30004; //获取咨询列表 （待接入，会话中，会话结束）
 CmdID_NotificationCS                          = 0x30005;//通知客服
 CmdID_NotificationUser                        = 0x30006;//通知用户
}

enum Status{
  option allow_alias = true;
  STATUS_WAITING      = 0;         // 待接入
  STATUS_SESSION      = 1;        // 会话中
  STATUS_CLOSED       = 2;        //会话结束
}

```

###接入客服
```java
message AccessCSRequest {
}
message  AccessCSResponse {
}
```
###关闭客服
```java
message CloseCSRequest {
    required uint32   consulting_type                               = 1;  //咨询类型
}
message  CloseCSResponse {
}
```
###客服转接
```java
message TransferCSRequest {
         required uint64   uid                                       = 1;  // 用户id
         required uint64   csid                                      = 2;  //转接给的 客服id
}
message  TransferCSResponse {
}
```
###获取咨询列表
```java
message ConsultingListRequest {
    required uint32   status                                       =1; //咨询状态
    optional uint64   start_time                                   = 2; // 开始时间
    optional uint64   end_time                                     = 3; // 结束时间
    optional uint32   consulting_type                              = 4; // 咨询类型
    optional uint64   csid                                         = 5; // 客服id
    optional uint32   max_count                                    = 6; // 最大条数
    optional unit64   consult_id                                   = 7; //最后一条的咨询id

    
}
message  ConsultingListResponse {
    message Consulting{
         required uint64   uid                                       = 1;  // 用户id
         required uint64   csid                                      = 2;  // 客服id
         required uint64   consulting_time                           = 3;  // 咨询时间
    }
    repeated Consulting Consultings                        = 1;
}
```

###通知客服
```java
message NotificationCS{
         required uint64   uid                                           = 1;  // 用户id
         required uint64   csid                                          = 2;  //被通知的客服id
         required uint32   status                                        =3; //咨询状态
}
```
###通知用户
```java
message NotificationCS{
         required uint32   status                                       =1; //咨询状态
}
```






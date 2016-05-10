内测地址：
Auth: (TCP) 125.77.22.103:1018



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

##Auth Server
###CmdID
```java
enum CmdID {
	CmdID_AuthToken = 0x0002; // 验证令牌
}
```

###验证令牌
```java
message AuthTokenRequest {
	required uint64   tenant_id           = 1;
	required uint64   uid                 = 2;
	required string   access_token        = 3;
	required string   token_sign          = 4; // 使用access_secret对token做HMAC_MD5计算
}
message AuthTokenResponse {
	required uint64   uid                 = 1;  // 用户id
	required uint64   point_id            = 2;  // 登录点id
	required string   session             = 3;  // IM session
	required string   access_addr         = 4;  // 接入地址
}
```

##Access Server
###CmdID
```java
enum CmdID {
	CmdID_Login = 0x1001;     // 登录
	CmdID_Logout = 0x1002;    // 退出
	CmdID_GetNonce = 0x1003;  // 获取随机数
	CmdID_ForceOffline   = 0x1004;  // 强制下线
	CmdID_BeForcedOffline = -0x1004; // 被踢下线通知
}
```

###登录
```java
enum Platform {
  UNKNOWN = 0;
  PC      = 1;
  ANDROID = 2;
  IOS     = 3;
  WEB     = 4;
}
message LoginRequest {
	required uint64   tenant_id           = 1;
	required uint64   uid                 = 2;
	required uint64   point_id            = 3;
	required string   response_code       = 4;  // nonce为key，对IM session作HMAC_MD5计算
	optional uint32   crypto              = 5;  // 0 不加密，1 用seesion作为key对body采用TEA加密
	optioanl uint32   platform            = 10; // 登陆平台
}
message LoginResponse {
}
```

###获取随机数
```java
message GetNonceRequest {
}
message GetNonceResponse {
	required string   nonce               = 1;
}
```

###退出
```java
message LogoutRequest {
}
message LogoutResponse {
}
```

##Messaging Server
###CmdID
```java
enum CmdID {
	CmdID_GetRecentContacts   = 0x10001;  // 获取最近联系人
	CmdID_LoadMsgs            = 0x10002;  // 读取聊天记录
	CmdID_SetRead             = 0x10003;  // 设置已读
	CmdID_GetMultiChatStatus  = 0x10004;  // 获取多人会话状态信息
    CmdID_DeleteContact       = 0x10005;  // 删除联系人
    CmdID_LoadSysMsgs         = 0x10104;  // 读取未读系统消息
	CmdID_ChatMsgArrived      = -0x10001; // 聊天消息到达通知
	CmdID_Chat                = 0x11001;  // 单聊
	
	CmdID_MultiChat           = 0x12001;  // 群聊
}

enum CType {
  option allow_alias = true;

  // 单聊
  CTYPE_USER        = 0;        // 用户
  CTYPE_CS          = 1;        // 客服
  CTYPE_SYSTEM      = 0x0F00;   // 系统消息 (cid:0 其他， cid:1 好友 cid:2 群组）

  // 群聊
  CTYPE_MULTI_MASK  = 0x1000;
  CTYPE_GROUP       = 0x1000;   // 普通群组
  CTYPE_CHATROOM    = 0x1001;   // 聊天室
  CTYPE_BROADCAST   = 0x1F00;   // 广播
  CTYPE_VOICEROOM   = 0x1002;   // 语聊房间
}

message ChatMsg {
	optional uint64   sender_uid        = 1;  // 发送方uid
	optional uint64   sender_point_id   = 2;  // 发送方登录点id
	optional uint64   msg_id            = 3;  // 消息id
	required uint64   msg_time          = 4;  // 消息时间
	optional string   content_type      = 10; // 内容类型
	optional string   content           = 11; // 内容
}
```

###读取聊天消息
读取从start_msg_id到end_msg_id最近的max_count条
```java
message LoadChatRequest {
	required uint32   ctype             = 1; // 联系人(用户/群)类型
	required uint64   cid               = 2; // 联系人/群/服务id
	optional uint64   start_msg_id      = 3; // 开始消息id
	optional uint64   end_msg_id        = 4; // 结束消息id
	required uint32   max_count         = 5; // 获取最大数量
        optional uint64   msg_time          = 6; // 时间
}
message LoadChatResponse {
	repeated ChatMsg  msgs              = 1;
}
```

###设置消息已读 
msg_id前的消息都会被设为已读
```java
message SetReadRequest {
	required uint32   ctype             = 1; // 联系人(用户/群)类型
	required uint64   cid               = 2; // 联系人(用户/群)id
	required uint64   msg_id            = 3; // 消息id
}
message SetReadResponse {
}
```

###获取最近联系人
个人，不包括群
```java
message GetRecentContactsRequest {
	optional uint64   start_time        = 1; // 开始时间
	optional uint64   end_time          = 2; // 结束时间
	optional uint32   max_count         = 3; // 最大条数
}
message GetRecentContactsResponse {
	message Contact {
		required uint32   ctype             = 1; // 联系人类型
		required uint64   cid               = 2; // 联系人id
		required uint64   acked_msg_id      = 3; // 已读的消息id
		required uint64   msg_time          = 4; // 联系时间
		required uint64   last_msg_id       = 5; // 最后的消息id
               required string   content_type      = 10;// 最后消息类型
               required string   content           = 11;// 最后消息内容
	}
  repeated  Contact contacts          = 1;
}
```

###消息到达通知
```java
message ChatMsgArrivedNotification {
	required uint32   ctype             = 1;  // 联系人(用户/群)类型
	required uint64   cid               = 2; // 联系人/群/服务id
       optional uint64   uid               = 3; // 联系人/NA/被服务对象用户id
	repeated ChatMsg  msgs              = 10; // 消息
}
```

###发送单聊消息
```java
message ChatRequest {
	optional uint32   ctype             = 1;  // 不填默认对象类型为普通用户
	required uint64   cid               = 2; // 联系人/服务id
	optional string   content_type      = 10; // 内容类型
	optional string   content           = 11; // 内容
}
message ChatResponse {
	required uint64   msg_id            = 1;  // 消息id
}
```

###发送群聊消息
```java
message MultiChatRequest {
	optional uint32   gtype             = 1;  // 不填默认对象类型为普通群
	required uint64   gid               = 2;  // 群id
	optional string   content_type      = 10; // 内容类型
	optional string   content           = 11; // 内容
}
message MultiChatResponse {
	required uint64   msg_id            = 1; // 消息id
}
```

###获取多人会话（群组、讨论组等）状态
```java
message GetMultiChatStatusRequest{
}
message GetMultiChatStatusResponse{
   message Status {
      required uint32   ctype             = 1;
      required uint64   cid               = 2;
      required uint64   acked_msg_id      = 3; // 已读的消息id
      required uint64   last_msg_id       = 4; // 最后的消息id
      required uint64   msg_time          = 6; // 最后消息时间
      required string   content_type      = 10;// 最后消息类型
      required string   content           = 11;// 最后消息内容
    }
    repeated Status status       = 1;
}
```
###从最近联系人列表删除
```java
message DeleteContactRequest{
    required uint32   ctype             = 1; // 联系人类型
    required uint64   cid               = 2; // 联系人id /群id/服务号id
}
message DeleteContactResponse{

}
```

##Apple Push Server
###CmdID
```java
enum CmdID {
  CmdID_PushSetToken    = 0x20001; // 设置token
}
```

###设置token
```java
message SetTokenRequest {
  optional string token = 3;
}
message SetTokenResponse {
}
```

###获取未读系统消息
```java
message LoadSysMsgsRequest{
}

message LoadSysMsgsResponse {
  repeated ChatMsg  msgs              = 1;
}
```


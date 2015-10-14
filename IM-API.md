##Auth Server
###CmdID
```java
enum CmdID {
  CmdID_Auth = 0x0001;
}
```
###验证
```java
message AuthRequest {
  required string   username            = 1;
  required string   pwd                 = 2;
}
message AuthResponse {
  required uint64   uid                 = 1;
  required uint64   point_id            = 2;  // 登录点id
  required string   session             = 3;
  required string   access_addr         = 4;
}
```

##Access Server
###CmdID
```java
enum CmdID {
  CmdID_Login = 0x1001;     // 登录
  CmdID_Logout = 0x1002;    // 退出
  CmdID_GetNonce = 0x1003;  // 获取随机数
}
```

###登录
```java
message LoginRequest {
  required uint64   uid                 = 1;
  required uint64   point_id            = 2;
  required string   response_code       = 3;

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
  CmdID_MsgArrived          = -0x10001; // 消息到达通知

  CmdID_Chat                = 0x11001;  // 单聊

  CmdID_GroupChat           = 0x12001;  // 群聊
}
enum CType {
  CTYPE_USER    = 0;  // 单聊
  CTYPE_GROUP   = 1;  // 群聊
}
message ChatMsg {
  optional uint64   sender_uid        = 1;
  optional uint64   sender_point_id   = 2;
  required uint64   msg_id            = 3;
  required uint64   msg_time          = 4;
  optional string   content_type      = 10;
  optional string   content           = 11;
}
```

###读取聊天消息
```java
message LoadChatRequest {
  required uint32   ctype             = 1;
  required uint64   cid               = 2;
  optional uint64   start_msg_id      = 3;
  optional uint64   end_msg_id        = 4;
  required uint32   max_count         = 5;
}
message LoadChatResponse {
  repeated ChatMsg  msgs              = 1;
}
```

###设置消息已读
```java
message SetReadRequest {
  required uint32   ctype             = 1;
  required uint64   cid               = 2;
  required uint64   msg_id            = 3;
}
message SetReadResponse {
}
```

###获取最近联系人
```java
message GetRecentContactsRequest {
  optional uint64   start_time        = 1;
  optional uint64   end_time          = 2;
  optional uint32   max_count         = 3;
}
message GetRecentContactsResponse {
  message Contact {
    required uint32   ctype             = 1;
    required uint64   cid               = 2;
    required uint64   acked_msg_id      = 3;
    required uint64   msg_time          = 4;
    required uint64   last_msg_id       = 5;
  }
  repeated  Contact contacts          = 1;
}
```

###消息到达通知
```java
message ChatMsgArrivedNotification {
  required uint32   ctype             = 1;
  required uint64   cid               = 2;
  repeated ChatMsg  msgs              = 10;
}
```

###发送单聊消息
```java
message ChatRequest {
  required uint64   cuid              = 2;
  optional string   content_type      = 10;
  optional string   content           = 11;
}
message ChatResponse {
  required uint64   msg_id            = 1;
}
```

###发送群聊消息
```java
message GroupChatRequest {
  required uint64   gid               = 2;
  optional string   content_type      = 10;
  optional string   content           = 11;
}
message GroupChatResponse {
  required uint64   msg_id            = 1;
}
```

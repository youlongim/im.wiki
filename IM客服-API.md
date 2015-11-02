##Customer Service Server
###CmdID
```java
enum CmdID {
 CmdID_InviteCS                   = 0x30001; // 请求客服
 CmdID_CloseCS                    = 0x30002; // 关闭客服
 CmdID_TransferCS                 = 0x30003; // 客服转接  
 CmdID_GetConsultingList          = 0x30004; // 获取咨询列表
}

enum Status{
  STATUS_WAITING      = 0;        // 待接入
  STATUS_OPENED       = 1;        // 会话中
  STATUS_CLOSED       = 2;        // 会话结束
}
enum  Role{
  ROLE_USER           = 0;        //用户
  ROLE_CS             = 1;        //客服
}

```

###请求客服
```java
message InviteCSRequest {
}
message InviteCSResponse {
}
```
###关闭客服
```java
message CloseCSRequest {
    required uint32   consulting_type          = 1;  //咨询类型
    required uint32   role                     = 2;  //谁触发关闭 0代表用户  1代表客服
}
message CloseCSResponse {
}
```
###客服转接
```java
message TransferCSRequest {
    required uint64   uid                     = 1;  // 用户id
    required uint64   staff_id                = 2;  // 转接给的 客服id
}
message TransferCSResponse {
}
```
###获取咨询列表
```java
message GetConsultingListRequest {
    optional uint64   start_time                     = 1; // 开始时间
    optional uint64   end_time                       = 2; // 结束时间
    optional uint32   status                         = 3; // 咨询状态
    optional uint32   consulting_type                = 4; // 咨询类型
    optional uint64   staff_id                       = 5; // 客服id
    optional uint32   max_count                      = 6; // 最大条数
    optional uint64   consult_id                     = 7; // 最后一条的咨询id

    
}
message GetConsultingListResponse {
    message Consulting {
         required uint64   uid                       = 1;  // 用户id
         required uint64   staff_id                  = 2;  // 客服id
         required uint64   consulting_time           = 3;  // 咨询时间
         required uint64   consult_id                = 4; // 咨询id
    }
    repeated Consulting Consultings                        = 1;
}
```







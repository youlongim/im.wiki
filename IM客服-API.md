##Customer Service Server
###CmdID
```java
enum CmdID {
 CmdID_InviteCS                   = 0x30001; // 请求客服
 CmdID_CloseCS                    = 0x30002; // 关闭客服
 CmdID_TransferCS                 = 0x30003; // 客服转接  
 CmdID_GetConsultingList          = 0x30004; // 获取历史咨询列表
 CmdID_GetPengdingList            = 0x30005; // 获取待接入列表
 CmdID_GetSessionList             = 0x30006; // 获取客服会话中列表
 CmdID_CSConfiguration            = 0x30007; // 客服配置
}

enum Status{
  STATUS_WAITING      = 0;        // 待接入
  STATUS_OPENED       = 1;        // 会话中
  STATUS_CLOSED       = 2;        // 会话结束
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
    required uint64   uid                     = 1;  // 用户id
    required uint64   staff_id                = 2;  // 客服id
    required uint32   consulting_type          = 3;  //咨询类型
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
###获取咨询历史列表
```java
message GetConsultingListRequest {
    optional uint64   start_time                     = 1; // 开始时间
    optional uint64   end_time                       = 2; // 结束时间
    optional uint32   consulting_type                = 3; // 咨询类型
    optional uint64   staff_id                       = 4; // 客服id
    optional uint32   max_count                      = 5; // 最大条数
    optional uint64   consult_id                     = 6; // 最后一条的咨询id
}
message GetConsultingListResponse {
    message Consulting {
         required uint64   uid                       = 1;  // 用户id
         required uint64   staff_id                  = 2;  // 客服id
         required uint64   consulting_time           = 3;  // 咨询时间
         required uint64   consult_id                = 4; // 咨询id
    }
    repeated Consulting consultings                        = 1;
}

```
###获取待接入列表
```java
message GetPengdingListRequest {
}
message GetPengdingListResponse {
    message Pengding {
         required uint64   uid                       = 1;  // 用户id
         required uint64   consulting_time           = 2;  // 咨询时间
    }
    repeated Pengding pengdings                        = 1;
}
```
###获取客服会话中列表
```java
message GetSessionListRequest {
}
message GetSessionListResponse {
    message CSSession {
         required uint64   uid                       = 1;  // 用户id
         required uint64   consulting_time           = 2;  // 咨询时间
    }
    repeated CSSession csSessions                        = 1;
}
```
###客服配置
```java
message CSConfigurationRequest {
    required  uint32   max_count                      = 1; // 最大条数
}
message CSConfigurationResponse {
}
```







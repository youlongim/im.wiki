# Example
```xml
<body>
  <p style='font-size:10px'>
    <em>Wow</em>, I&apos;m <span style='color:green'>green</span>
    with <strong>envy</strong>!
  </p>
</body>
```

# 聊天消息内容格式
## Elements
* &lt;br/&gt;
* &lt;em/&gt;
* &lt;strong/&gt;
* &lt;p/&gt;
_`attr: style`_
* &lt;span/&gt;
_`attr: style`_
* &lt;a/&gt;
_`attr: href style`_
* &lt;img/&gt;
_`attr: src width height`_

##Style
* background-color
* color
* font-family
* font-size
* font-style
* font-weight

#系统通知内容格式

##被加为好友
```xml
<message type="friends added", uid=123 />
```
##被删除好友
```xml
<message type="friends removed", uid=123 />
```

##群组创建
```xml
<message type="group created", gid=123, gtype=1, name="群名称" />
```
##群组解散
```xml
<message type="group dismissed", gid=123, gtype=1 />
```
##被加入群
```xml
<message type="group added", gid=123, gtype=1 />
```
##被踢出群
```xml
<message type="group removed", gid=123, gtype=1 />
```


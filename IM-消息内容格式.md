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
* **&lt;br/&gt;**
* **&lt;em/&gt;**
* **&lt;strong/&gt;**
* **&lt;p/&gt;**
_`attr: style`_
* **&lt;span/&gt;**
_`attr: style`_
* **&lt;a/&gt;**
_`attr: href style`_
* **&lt;img/&gt;**
_`attr: src width height`_    
_e.g. `<img src="store://(md5)" height="200" width="200" thumbnail="1"/>`_
* **&lt;audio/&gt;**
_`attr: src duration(秒)`_    
_e.g. `<audio src="store://(md5)" duration="10" />`_
* **&lt;video/&gt;**
_`attr: src duration(秒)`_    
_e.g. `<video src="store://(md5)" duration="10" />`_
* **&lt;file/&gt;**
_`attr:`_    
_e.g. `<file src="store://(md5)" name="文件名" size="文件大小"/>`_
* **&lt;location/&gt;**
_`attr:`_    
_e.g. `<location points="116.368624,39.986619" />`_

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
<message type="friend added"><user id=123 /></message>
```
##被删除好友
```xml
<message type="friend removed"><user id=123 /></message>
```

##群组创建
```xml
<message type="group created"><group id="123", type="4096", name="群名称" /></message>
```
##群组解散
```xml
<message type="group dismissed"><group id="123", type="4096" /></message>
```
##被加入群
```xml
<message type="group added"><group id="123", type="4096" /></message>
```
##被踢出群
```xml
<message type="group removed"><group id="123", type="4096" /></message>
```
##是否被禁言
```xml
<message type="group don speech"><group id="123", type="4096" forbid="0"/></message>
```
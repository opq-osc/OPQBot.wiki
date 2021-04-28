获取指定QQ号的Session
```go
s := opqBot.Session.SessionStart(packet.FromUserID)

	Set(key, value interface{}) error // 设置
	Get(key interface{}) interface{}  // 获取Value
	GetString(key interface{}) string // 获取Value (String)
	GetInt(key interface{}) int       // 获取Value (Int)
	Delete(key interface{}) error     // 删除Key
	QQ() int64                        // 获取当前Session的QQ
```
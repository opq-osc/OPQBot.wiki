# OPQBot
## 相关函数
### func NewBotManager(QQ int64, OPQUrl string) BotManager
获取BotManager对象，初始化机器人
### func (b *BotManager) Start() error
启动机器人
### func (b *BotManager) Send(sendMsgPack SendMsgPack)
将要发送的消息递送至发送消息管道，发送消息管道以1s一个的速度处理和发送消息
```golang
opqBot.Send(OPQBot.SendMsgPack{
	SendType:   OPQBot.SendTypeTextMsg,
	SendToType: OPQBot.SendToTypeGroup,
	ToUserUid:  packet.FromGroupID,
	Content:    OPQBot.SendTypeTextMsgContent{Content: "成功赞了" + strconv.Itoa(success) + "次"},
})
```
### func (b *BotManager) Stop()
停止机器人
### func (b *BotManager) ReCallMsg(GroupID, MsgRandom int64, MsgSeq int) error 
撤回消息
### func (b *BotManager) RefreshKey() error 
刷新Key
### func (b *BotManager) GetUserInfo(qq int64) (UserInfo, error) 
获取指定qq的用户信息
### func (b *BotManager) Zan(qq int64, num int) int
赞某人`num`次,返回成功赞的次数 (不准确! 要获取准确信息请用`GetUserInfo`函数)
### func (b *BotManager) At(qqs []int64) string
返回At的宏
### func (b *BotManager) AtAll() string
返回At所有人的宏
### func (b *BotManager) AddEvent(EventName string, f interface{}) error 
添加事件
#### EventName及对应的结构

* EventNameOnFriendMessage
OPQBot.FriendMsgPack

* EventNameOnGroupMessage
OPQBot.GroupMsgPack

* EventNameOnGroupJoin
OPQBot.GroupJoinPack

* EventNameOnGroupAdmin
OPQBot.GroupAdminPack

* EventNameOnGroupExit
OPQBot.GroupExitPack

* EventNameOnGroupExitSuccess
OPQBot.GroupExitSuccessPack

* EventNameOnGroupAdminSysNotify
OPQBot.GroupAdminSysNotifyPack

* EventNameOnGroupRevoke
OPQBot.GroupRevokePack

* EventNameOnGroupShut
OPQBot.GroupShutPack

* EventNameOnGroupSystemNotify
OPQBot.GroupSystemNotifyPack

* EventNameOnDisconnected
无

* EventNameOnConnected
无

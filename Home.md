# OPQBot
[TOC]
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
```
	SendTypeTextMsg
	SendTypePicMsgByUrl      
	SendTypePicMsgByLocal     
	SendTypePicMsgByMd5        
	SendTypeVoiceByUrl           
	SendTypeVoiceByLocal       
	SendTypeXml                 
	SendTypeJson                  
	SendTypeForword            
	SendTypeReplay            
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

|EventName|对应函数内参数的结构|
|-|-|
|EventNameOnFriendMessage|OPQBot.FriendMsgPack|
|EventNameOnGroupMessage|OPQBot.GroupMsgPack|
|EventNameOnGroupJoin|OPQBot.GroupJoinPack|
|EventNameOnGroupAdmin|OPQBot.GroupAdminPack|
|EventNameOnGroupExit|OPQBot.GroupExitPack|
|EventNameOnGroupExitSuccess|OPQBot.GroupExitSuccessPack|
|EventNameOnGroupAdminSysNotify|OPQBot.GroupAdminSysNotifyPack|
|EventNameOnGroupRevoke|OPQBot.GroupRevokePack|
|EventNameOnGroupShut|OPQBot.GroupShutPack|
|EventNameOnGroupSystemNotify|OPQBot.GroupSystemNotifyPack|
|EventNameOnDisconnected|无|
|EventNameOnConnected|无|

#### 例子
```golang
	err = opqBot.AddEvent(OPQBot.EventNameOnFriendMessage, func(botQQ int64, packet OPQBot.FriendMsgPack) {
		if packet.Content == "赞我" {
			i, ok := ZanNote[packet.FromUin]
			if ok {
				if i == time.Now().Day() {
					opqBot.Send(OPQBot.SendMsgPack{
						SendType:   OPQBot.SendTypeTextMsg,
						SendToType: OPQBot.SendToTypeFriend,
						ToUserUid:  packet.FromUin,
						Content:    OPQBot.SendTypeTextMsgContent{Content: "今日已赞!"},
					})
					return
				}
			}
			opqBot.Send(OPQBot.SendMsgPack{
				SendType:   OPQBot.SendTypeTextMsg,
				SendToType: OPQBot.SendToTypeFriend,
				ToUserUid:  packet.FromUin,
				Content:    OPQBot.SendTypeTextMsgContent{Content: "正在赞请稍后！"},
			})
			success := opqBot.Zan(packet.FromUin, 50)
			opqBot.Send(OPQBot.SendMsgPack{
				SendType:   OPQBot.SendTypeTextMsg,
				SendToType: OPQBot.SendToTypeFriend,
				ToUserUid:  packet.FromUin,
				Content:    OPQBot.SendTypeTextMsgContent{Content: "成功赞了" + strconv.Itoa(success) + "次"},
			})
			ZanNote[packet.FromUin] = time.Now().Day()
			return
		}
		if c := strings.Split(packet.Content, " "); len(c) >= 2 {
			if c[0] == "#查询" {
				log.Println(c[1])
				qq, err := strconv.ParseInt(c[1], 10, 64)
				if err != nil {
					opqBot.Send(OPQBot.SendMsgPack{
						SendType:   OPQBot.SendTypeTextMsg,
						SendToType: OPQBot.SendToTypeFriend,
						ToUserUid:  packet.FromUin,
						Content:    OPQBot.SendTypeTextMsgContent{Content: err.Error()},
					})
				}
				user, err := opqBot.GetUserInfo(qq)
				log.Println(user)
				if err != nil {
					opqBot.Send(OPQBot.SendMsgPack{
						SendType:   OPQBot.SendTypeTextMsg,
						SendToType: OPQBot.SendToTypeFriend,
						ToUserUid:  packet.FromUin,
						Content:    OPQBot.SendTypeTextMsgContent{Content: err.Error()},
					})
				} else {
					var sex string
					if user.Sex == 1 {
						sex = "女"
					} else {
						sex = "男"
					}
					opqBot.Send(OPQBot.SendMsgPack{
						SendType:   OPQBot.SendTypeTextMsg,
						SendToType: OPQBot.SendToTypeFriend,
						ToUserUid:  packet.FromUin,
						Content:    OPQBot.SendTypeTextMsgContent{Content: fmt.Sprintf("用户:%s[%d]%s\n来自:%s\n年龄:%d\n被赞了:%d次\n", user.NickName, user.QQUin, sex, user.Province+user.City, user.Age, user.LikeNums)},
					})
				}
			}
		}
		log.Println(botQQ, packet)
	})
	if err != nil {
		log.Println(err.Error())
	}
```

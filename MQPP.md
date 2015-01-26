#Introduction

**MQPP**(Message Queue Push Protocol)消息隊列交換協議是一種推送通知(Push Notification)服務協議.提供單點推送,群體推送,訂閱/發布模式.參考MQTT的設計模式.

> 1. 使用單點推送,可以方便用戶推送消息到指定的客戶端.
> 2. 使用群體推送,針對小用戶群可以更加及時的發送到用戶客戶端.
> 3. 使用發布/訂閱模式,可以為大量用戶提供消息.
> 4. 服務器只暫存消息,數據更安全.
> 5. 有三種發布/推送質量:
>  * "至多一次" 消息依賴底層的TCP/IP網絡,消息可能會丟失或重複
>  * "至少一次" 確保消息送達,但消息可能會重複
>  * "只有一次" 確保消息送達一次
> 6. 輕量級協議,固定頭僅2byte.數據交換最小化,降低網絡流量.

其實這個協議有個很重要的考慮點 "如何在最小的數據量下完成數據交換" 壓縮頭數據是最簡單的方法,內容數據流也會根據情況進行壓縮,為了移動端考慮這種壓縮方法不能有過於大量的運算.這是最頭疼的~

為了讓Alive包足夠的小,在建立連接的時候做連接ID綁定.

#Fixed header
<table>
<tr><th align="center">bit</th><th align="center">7</th><th align="center">6</th><th align="center">5</th><th align="center">4</th><th align="center">3</th><th align="center">2</th><th align="center">1</th><th align="center">0</th></tr>
<tr><td align="center">Byte 1</td><td colspan="4" align="center">Message Type</td><td colspan="2" align="center">QoS</td><td align="center">DUP</td><td align="center">RETAIN</td></tr>
<tr><td align="center">Byte 2</td><td colspan="8" align="center">Remaining Length</td></tr>
</table>

##Message Type
|Mnemonic   |Enumeration|Description                  |
|:----------|:---------:|-----------------------------|
|CONNECT    |     0     |Client Request Connect       |
|CONAUTH    |     1     |Connect Authorization success|
|PUBLISH    |     2     |Publish Message Request      |
|PUBREL     |     3     |Publish Release              |
|PUBCOMP    |     4     |Publish Complete             |
|SUBSCRIBE  |     5     |Subscribe Request            |
|SUBAUTH    |     6     |Subscribe Authorization      |
|UNSUBSCRIBE|     7     |Unsubscribe Request          |
|UNSUBAUTH  |     8     |Unsubscribe Authorization    |
|PULLMSG    |     9     |Pull Subscribe Message       |
|PUSHMSG    |    10     |Push Message                 |
|           |    11     |                             |
|ALIVEREQ   |    12     |Alive Request                |
|ALIVERES   |    13     |Alive Response               |
|DISCONNECT |    14     |Disconnecting                |
|RETAIN     |    15     |RETAIN                       |

##QoS (Quality of Service)
|QoS value |bit 2 |bit 1 |Description                              |
|:--------:|:----:|:----:|:----------------------------------------|
|0         |0     |0     |At most once Fire and Forget <=1         |
|1         |0     |1     |At least once Acknowledged delivery >=1  |
|2         |1     |0     |Exactly once Assured delivery =1         |

##DUP (Duplicate delivery)
This flag is set when the client or server attempts to re-deliver a PUBLISH, PUBREL, SUBSCRIBE or UNSUBSCRIBE message. This applies to messages where the value of QoS is greater than zero (0), and an acknowledgment is required. When the DUP bit is set, the variable header includes a Message ID.

##RETAIN
always 0.

#Message
##Alive Mode
Request: SubscribeCheck

Response: IsNewTitle [NewTitleID]

##Publish/Subscribe Mode
PublishToken PublishTitle/MessageID PublishAuthority PublishContent


##Push Message to Someone/SomePeople Mode
SendingUserID ReceivingUserID MessageID MessageContent 

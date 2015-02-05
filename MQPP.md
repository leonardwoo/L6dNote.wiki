#Introduction

**MQPP**(Message Queue Push Protocol)消息隊列交換協議是一種推送通知(Push Notification)服務協議.提供單點推送,群體推送,訂閱/發布模式.參考MQTT的設計模式.

> 1. 使用單點推送,可以方便用戶推送消息到指定的用戶,或者其他設備.
> 2. 使用群體推送,針對小用戶群可以更加及時的發送到用戶客戶端.
> 3. 推送模式使用RSA加密,數據更安全.
> 4. 使用發布/訂閱模式,可以為大量用戶提供消息.
> 5. 服務器只做隊列,不保存消息,數據更安全.
> 6. 輕量級協議,固定頭僅2byte.數據交換最小化,降低網絡流量.

其實這個協議有個很重要的考慮點 "如何在最小的數據量下完成數據交換" 壓縮頭數據是最簡單的方法,內容數據流也會根據情況進行壓縮,為了移動端考慮這種壓縮方法不能有過於大量的運算.這是最頭疼的~

為了讓Alive包足夠的小,在建立連接的時候用戶Token和設備ID綁定.

#Fixed header
|Byte   |Description      |
|:-----:|-----------------|
|Byte 1 |Message Type     |
|Byte 2 |Remaining Length |

##Message Type
|Mnemonic   |Enumeration|Description                            |
|:----------|:---------:|---------------------------------------|
|Reserved   |     0     |Reserved                               |
|CONNECT    |     1     |Client Request Connect                 |
|CONNACK    |     2     |Connect Acknowledgment                 |
|ALIVEREQ   |     3     |Alive Request                          |
|ALIVERES   |     4     |Alive Response                         |
|PUBLISH    |     5     |Publish Message Request                |
|PUBREC     |     6     |Publish Received                       |
|PUBREL     |     7     |Publish Release                        |
|PUBCOMP    |     8     |Publish Complete                       |
|SUBSREQ    |     9     |Subscribe Request                      |
|SUBSACK    |    10     |Subscribe Acknowledgment               |
|UNSUBREQ   |    11     |Unsubscribe Request                    |
|UNSUBACK   |    12     |Unsubscribe Acknowledgment             |
|PULLMSGREQ |    13     |Pull Subscribe Message Request         |
|PULLMSGREC |    14     |Pull Subscribe Message Received        |
|SENSMSGREQ |    15     |Send Single Push Message Request       |
|SENPMSGREQ |    16     |Send People Push Message Request       |
|RECESMSG   |    17     |Receive Single Push Message            |
|RECRPMSG   |    18     |Receive People Push Message            |
|GETUSRPKREQ|    19     |Get User Public Key Request            |
|GETUSRPKREC|    20     |Get User Public Key Received           |
|PUSHODEVREQ|    21     |Push Message to other device request   |
|PUSHODEVACK|    22     |Push Message to other device Acknowledgment|
|RECMSGFODEV|    23     |Receive Message from other device      |
|DISCONNECT |   128     |Disconnecting                          |
|Reserved   |  129~255  |Reserved                               |

#Protocol version
The protocol version is present in the variable header of a CONNECT message.The field is an 8-bit unsigned value that represents the revision level of the protocol used by the client. The value of the Protocol version field for the current version of the protocol, 1 (0x01), is shown in the table below.

#Message
##Connection Mode(Need Server Public Key)
Request 1: AuthInfo(Username+Password) ClientType DeviceID(GUID) UserPublicKey

Response 2: UserToken PublishToken

##Alive Mode
Request 3: SubscribeCheck(half byte) ConnectionCheck(half byte)

Response 4: IsNewTitle [MessageID]

##Publish Message Mode
Request 5: PublishToken PublishAuthority EncodedCharacterData PublishContent

Response 6: MessageID

Request 7: PublishToken MessageID 

Response 8: IsSuccess MessageID

##Pull Subscribe Message Mode
Request 13: MessageID UserTonken

Response 14: PublishToken EncodedCharacterData PublishContent

##Get User Public Key
Request 19: UserToken

Response 20: UserPublicKeyWithSelfPublicKey

##Push Message to Someone Mode
Request 15: ReceiverUserToken MessageID SecurityMessagePackageWithReceiverPublicKeyEncrypt(EncodedCharacterData MessageContent)

##Push Message to SomePeople Mode
Request 16: ReceiverUserToken MessageID SecurityMessagePackageWithServerPublicKeyEncrypt(EncodedCharacterData MessageContent)

> Server will decrypt message package and encrypt with receiver public key.

##Receive Push Message From Someone
Response 17: SenderUserToken SenderClientType SecurityMessagePackage

##Receive Push Message From SomePeople
Response 18: SenderUserToken SenderClientType SecurityMessagePackage

##Send Push Message From Other Device
Request 21: ReceiveClientDeviceID EncodedCharacterData MessageContent

Response 22: MessageID 

##Receive Push Message From Other Device
Response 23: SenderClientType EncodedCharacterData MessageContent

#Client Type
<table>
<tr>
  <th align="center">Type Value</th>
  <th>3</th>
  <th>2</th>
  <th>1</th>
  <th>0</th>
  <th>Description</th>
</tr>
<tr>
  <td align="center">0</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
  <td>Reserved</td>
</tr>
<tr>
  <td align="center">1</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
  <td>1</td>
  <td>iOS</td>
</tr>
<tr>
  <td align="center">2</td>
  <td>0</td>
  <td>0</td>
  <td>1</td>
  <td>0</td>
  <td>Android</td>
</tr>
<tr>
  <td align="center">3</td>
  <td>0</td>
  <td>0</td>
  <td>1</td>
  <td>1</td>
  <td>Windows Phone</td>
</tr>
<tr>
  <td align="center">4</td>
  <td>0</td>
  <td>1</td>
  <td>0</td>
  <td>0</td>
  <td>Firefox OS</td>
</tr>
<tr>
  <td align="center">5</td>
  <td>0</td>
  <td>1</td>
  <td>0</td>
  <td>1</td>
  <td>Apple OS X</td>
</tr>
<tr>
  <td align="center">6</td>
  <td>0</td>
  <td>1</td>
  <td>1</td>
  <td>0</td>
  <td>Windows</td>
</tr>
<tr>
  <td align="center">7</td>
  <td>0</td>
  <td>1</td>
  <td>1</td>
  <td>1</td>
  <td>Linux</td>
</tr>
<tr>
  <td align="center">8</td>
  <td>1</td>
  <td>0</td>
  <td>0</td>
  <td>0</td>
  <td>Firefox Add-on</td>
</tr>
<tr>
  <td align="center">9</td>
  <td>1</td>
  <td>0</td>
  <td>0</td>
  <td>1</td>
  <td>Chrome App</td>
</tr>
<tr>
  <td align="center">10</td>
  <td>1</td>
  <td>0</td>
  <td>1</td>
  <td>0</td>
  <td>Sarfai Pulgin</td>
</tr>
<tr>
  <td align="center">11</td>
  <td>1</td>
  <td>0</td>
  <td>1</td>
  <td>1</td>
  <td>Opera Pulgin</td>
</tr>
<tr>
  <td align="center">15</td>
  <td>1</td>
  <td>1</td>
  <td>1</td>
  <td>1</td>
  <td>Other Client</td>
</tr>
</table>

> 為了壓縮字節,Client Typt和Protocol Version是一個字節.

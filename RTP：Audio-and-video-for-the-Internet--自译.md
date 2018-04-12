## 5.1 RTCP的组件
&emsp;&emsp;一个RTCP的应用有3个部分: 报文结构、时间规则，和参与者数据库。<br/>
有几种类型的RTCP报文。5种标准的报文类型会在5.3 RTCP报文格式中描述，并随后附有报文集成放入复合报文中被发送。验证RTCP报文正确性的算法会在报文有限性的章节中描述。<br/>
&emsp;&emsp;这样复合的报文会被周期发送，基于规定的准则，这个会在后面章节Timing rules中描述。发送报文的间隔被叫做"报告间隔"。所有的RTCP活动都是在这些报告间隔中发生。除了报文发送间隔外，基于这个时间间隔，接受者的质量统计也会被计算出来，并且更新源描述和音视频同步之间的时间也需要计算出来。这些时间间隔根据会话大小或场景中的报文格式而变化。<br/>
&emsp;&emsp;典型的例子，针对小型的会话，间隔时间可以设置成5秒；而那些大型的会话组，可以把时间间隔设置成几分钟。<br/>
&emsp;&emsp;发送者应该特别考虑设定的报告间隔，因为source description和音视频同步信息发送比较频繁。而接受者的报告就没有那么频繁。<br/>
&emsp;&emsp;每个会话应用都会维护一个数据库，数据库的信息来源于接收到的RTCP报文。这个数据库被用于填写周期发送的RR接受者报告报文发，也用于接收音频、视频的同步和维护source description信息。<br/>
&emsp;&emsp;参与者数据库隐私安全部分会在后面的安全与隐私章节描述。

## 5.2 RTCP报文的传输
&emsp;&emsp;每个RTP的会话是由一个IP地址和一对UDP port组成: <br/>
* 一个为rtp
* 一个为rtcp<br/>
&emsp;&emsp;rtp的数据端口号是偶数，rtcp的端口号为rtp端口号+1。举例，如果媒体数据发送到udp port 5004，那么rtcp就会发送到5005. 所有会话中的参与者都应该发送组合的RTCP报文，相反的，也将接收到其他参与者发送的RTCP组合报文。既然所有的反馈都会在多方会话中被发送给所有参与者:单播就发送给中转服务器，它会中转数据，或者可以直接通过组播。RTCP的点到点性质让每个会话中的参与者都能得到其他参与者的信息: 是否在线、接收质量、个人信息，比如姓名、email、地址和电话号码。
## 5.3 RTCP报文格式
在RTP规范中，定义了5种RTCP报文:
* RR: 接受者报告
* SR: 发送者报告
* SDES: source description 源信息报告
* BYE: 成员管理报告
* APP: 自定义报告

图5.1描述基本的RTCP格式。
![basic rtcp format](https://github.com/runner365/read_book/blob/master/RTP_RTCP/pic/basic_rtcp_packet_format.png)
<br/>
&emsp;&emsp;5种格式都是4字节为长度单位，组成部分如下:
+ Version number(V). 当前版本为2，也可以说没有其他版本在用。
+ Padding(P). 这个标志位表示是否补位。如果这个位置1，表示报文最后会有补齐。关于这个的使用注意事项，会在后面的章节详细描述
+ Item count(IC). 除了一些固定的报文信息，一些报文后面会有项目列表。IC就是表示项目列表的数量。
(这个字段对于不同的RTCP类型有不同的含义)。最大支持31个项，当然也受限于网络单元。如果超过31项要发送，需要分解成多个RTCP来<br/>
发送。IC=0以为项为空(但是并不以为报文为空)。报文的一些类型IC做其他的用途。
+ Packet type(PT). PT表示报文类型，5中标准的报文类型已经被定义，更多的报文类型会在未来被协议定义。
+ Length. 这个字段表示报文头后面内容的长度，单位是32bits，也就是4字节。所以如果你用字节来标识长度的话，可定会造成不连续<br/>
的问题。0也是合理的值，表示只有头信息不符(这时头中的IC字段也肯定是0)

&emsp;&emsp;在RTCP头后面的就是RTCP数据(数据基于具体的RTCP类型)和可选的pad补充字段。多个RTCP头和数据的合成在一起就是一个RTCP报文，当然只一个RTCP头和数据也可以。5种标准报文在本章会介绍。RTCP报文很少单独发送;相反RTCP是一起打包发送。每一个RTCP报文会被UDP/IP封装发送。如果RTCP报文需要加密,那么RTCP报文会有前缀。这个RTCP报文的结构会在图5.2中显示:<br/>
![RTCP_transport](https://github.com/runner365/read_book/blob/master/RTP_RTCP/pic/RTCP_Trasnport.png)<br/>
&emsp;&emsp;RTCP报文的组合打包发送，具体的组包方式会在本章的"Packing Issues"中描述。下面详细介绍5中标准的RTCP报文。
## 5.4 RTCP RR: Receiver Reports
&emsp;&emsp;RTCP报文中重要的一项是接收者质量报告，它通过RR报文来完成，由数据接收方发送。<br/>
### 5.4.1 RTCP RR的格式
&emsp;&emsp;RR报文的RTCP类型是201，报文格式在图5.3所示。接收者报文包含了rtp接收者的SSRC，后面跟着0个或多个报告数据，具体个数由RC字段定义<br/>
![rtcp_rr_packet](https://github.com/runner365/read_book/blob/master/RTP_RTCP/pic/RTCP_RR_PACKET.png)<br/>
&emsp;&emsp;每个RR报文内容都描述了一个时间间隔接收RTP报文的质量情况。每个RR头后面最大能携带31个RR报告块。如果超过31个报告块，就要划分成多个RTCP报文发送。每个RR的报告数据库有7个字段，共24个字节。(这里说的RR数据块是报告发送方SSRC字段后面的数据)<br/>
&emsp;&emsp;reportee SSRC定义的是接收RR报文方的SSRC。<br/>
&emsp;&emsp;cumulative number of packets lost(RTP报文丢失数)是24bit大小的整数，是期待接收到的RTP报文个数-实际收到报文个数。期待接收到报文的个数由：RTP中最新的sequence-第一个sequence。实际接收到的报文包括晚到，或重复到的，所以实际接收到的报文个数是有可能比大于期待的理论个数，这个字段有可能是负数。这个字段是基于整个RTP会话过程来计算的，而不是基于RTCP RR发送周期来计算的。这个字段最大的正数是0x7fffff。<br/>
&emsp;&emsp;loss fraction是在RR报告周期内，用丢失报文个数/期望收到报文个数。这个字段的表示方式是，丢失报文个数/期待报文个数x256。举例，如果丢失率是1/4，那么这个字段就是1/4x256=64。如果实际接收的个数大于期待接收的个数(因为会有重复报文、晚到的报文)，那么这个字段填写0。<br/>
&emsp;&emsp;interarrival jitter是网络传输时间估计值，表示rtp发送方报文发送的网络时间。该字段用时间戳表示，所以它用32位bits无符号整型表示，同RTP时间戳。<br/>
&emsp;&emsp;为了计算网络传输时间的变化，必须测量网络传输时间。因为RTP发送者和接受者都没有同步时钟，所以也不大可能精确计算出绝对的报文发送时间。相反相对的报文发送时间就要通过RTP报文中的时间戳，与接收方本地时间戳来进行计算。计算需要rtp接受者为每个源都维护一个时间，并且时间用与源都一致的时间频率。因为缺少rtp发送者和接受者的时间同步，相对的发送时间就会有未知的变数。但这不是问题，因为我们就是对发送时间的变化感兴趣: rtp接收方收到两个报文的时间差，对rtp发送方发送两个报文的时间差。接下来的算法，就是通过两个未同步的时间进行相减。<br/>
&emsp;&emsp;如果Si是RTP报文内的时间戳，Ri是服务器接收到RTP报文的时间，那么**相对的**传输时间就是(Ri-Si)。对于两个连续的RTP报文i和j，差值就是应该如下表示:&emsp;D(i,j) = (Rj-Sj) - (Ri-Si) <br/>
&emsp;&emsp;需要注意的是，Rx和Sx都是无符号32位整型，但是D(i,j)却是有符号整型。<br/>
&emsp;&emsp;那么到达间隔的jitter就是，每次报文到达，都用当前报文和上次到达报文计算出D(i,j)(这两个报文不一定是sequence连续的)。Jitter就被维护成一个平均值，计算公式如下:<br/>
**J(i) = J(i-1) + (|D(i-1, i)|-J(i-1))/16**;<br/>
&emsp;&emsp;无论RR报文什么时候生成，当前最新的J(i)就应该被放入interarrival jitter字段中。<br/>
&emsp;&emsp;LSR(Last sender report timestamp)，是最近收到发送方的RTCP SR报文中64位时间戳(NTP时间戳)中间的32位(有点变态，为什么是中间的32位)，如果没有SR收到，该字段填写0.<br/>
&emsp;&emsp;DLSR(delay since last sender report)，单位是1/65536秒，是接收到最新SR报文和当前发送RR报文的时间差。如果没有收到SR报文，该字段为0。<br/>
### 5.4.2 详解一下RR数据
&emsp;&emsp;通过RR进行接收质量不仅对发送者有帮助，也对参与者和第三方管理有好处。通过RR的反馈，发送者可以调整发送速度。此外，其他的参与者能判断出问题出在本地还是，其他人的质量也如此，并且网络监控着可以通过RR的和其他RTCP报文得知网络的状况。<br/>
&emsp;&emsp;发送者能通过RR中的LSR和DLSR字段计算出**RTT**(round-trip time 发送者与接受者之间网络来回耗时)。发送者接收到RR后，通过当前时间戳减去RR中的LSR字段，就得到发送SR和接收RR之间的时间差。然后，再减去RR中的DLSR，也就是去掉RR发送方内部接收RR和发送SR的时间差，这样就得到了RTT.<br/>
**RTT= RTP发送方本地时间 - RR中LSR - RR中DLSR** <br/>
(注意，这里的计算需要计算前统一一下时间单位) <br/>
具体如图5.4所示:

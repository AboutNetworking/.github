# 网络协议与通信框架

通用网络协议、RPC、消息队列、可靠传输与网络工具。Unity 联机组件见 AboutUnityNetworking，服务端工程见 AboutServer。

[查看全部仓库](https://github.com/orgs/AboutNetworking/repositories) · [Unity 网络通信](https://github.com/AboutUnityNetworking) · [服务端框架与后端组件](https://github.com/AboutServer)

## 可靠传输与 KCP

- [kcp](https://github.com/AboutNetworking/kcp)　KCP 原版，用 C 实现的可靠传输协议
- [kcp-csharp](https://github.com/AboutNetworking/kcp-csharp)　C# 版 KCP，面向低分配场景
- [csharp-kcp](https://github.com/AboutNetworking/csharp-kcp)　基于 DotNetty 的 C# 实现，支持前向纠错（FEC）
- [lua-kcp](https://github.com/AboutNetworking/lua-kcp)　KCP 的 Lua 绑定
- [NetManager](https://github.com/AboutNetworking/NetManager)　基于 KCP 的 .NET 通信库及客户端、服务端示例

## 底层网络通信

- [NewLife.Net](https://github.com/AboutNetworking/NewLife.Net)　.NET 网络通信框架
- [uSockets](https://github.com/AboutNetworking/uSockets)　跨平台异步网络与事件处理
- [znet](https://github.com/AboutNetworking/znet)　轻量级 C 网络库
- [netty](https://github.com/AboutNetworking/netty)　Java 异步事件驱动网络框架
- [Nethostfire](https://github.com/AboutNetworking/Nethostfire)　支持 Unity 集成的 C# UDP 通信库
- [Hazel-Networking](https://github.com/AboutNetworking/Hazel-Networking)　C# 面向连接的消息传输库

## 实时通信与 RPC

- [confluent-kafka-dotnet](https://github.com/AboutNetworking/confluent-kafka-dotnet)　Apache Kafka 的 .NET 客户端
- [icerpc-csharp](https://github.com/AboutNetworking/icerpc-csharp)　支持 QUIC 和双向流的 C# RPC 框架
- [MagicOnion](https://github.com/AboutNetworking/MagicOnion)　基于 gRPC 的 .NET 实时通信框架，支持 Unity
- [socket.io](https://github.com/AboutNetworking/socket.io)　基于事件的双向实时通信
- [MobileIMSDK](https://github.com/AboutNetworking/MobileIMSDK)　支持 UDP、TCP 和 WebSocket 的跨平台即时通信框架

## 游戏网络与同步

- [DarkRift](https://github.com/AboutNetworking/DarkRift)　多人游戏通信库，支持独立服务器和 Unity 集成
- [PleaseResync](https://github.com/AboutNetworking/PleaseResync)　C# 回滚网络同步库

## 应用层协议

- [dotnet-rest-client](https://github.com/AboutNetworking/dotnet-rest-client)　.NET REST 客户端
- [RtspClientSharp](https://github.com/AboutNetworking/RtspClientSharp)　C# RTSP 客户端
- [MailKit](https://github.com/AboutNetworking/MailKit)　支持 IMAP、POP3 和 SMTP 的 .NET 邮件库，跟踪上游 master 分支。

## 网络穿透与转发

- [titanium-web-proxy](https://github.com/AboutNetworking/titanium-web-proxy)　C# HTTP 与 HTTPS 代理库
- [natpass](https://github.com/AboutNetworking/natpass)　内网穿透与远程开发

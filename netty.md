### 1.Netty是 一个异步事件驱动的网络应用程序框架，用于快速开发可维护的高性能协议服务器和客户端
* netty能提供的功能
  > * 实现类似Tomcat的功能：web服务器
  > * 基于socket编程：netty可以同时编写客户端和服务端（与Java提供的socket相关api异曲同工）

* netty支持自定义的协议：规范好请求由哪些部分组成、请求头是什么、请求的内容长度是多少、请求的真正内容、分隔符、结束符等。当定义好这些规范后，netty就可以对请求进行编解码，发送出去。
* 不管netty的程序是简单还是复杂，它服务端的整体编写代码的流程都是不变的
  > * Server类：定义两个事件循环组，创建ServerBootStrap，绑定到端口号上
  > * ServerInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0:接收请求，进行业务处理后，将响应返回
  > * 自定义handler类，覆写netty所提供的事件回调方法
* netty实现http的功能（web服务器），netty服务器端的构建过程
  > * Server类：定义两个事件循环组，创建ServerBootStrap，绑定到端口号上
  > * ServerInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0
* netty实现socket程序，与http程序的异同点是：相同点都有server。不同点在于对于http的应用来说，客户端可以用浏览器或curl等命令发送请求，作为客户端访问服务器；对于socket程序来说，服务端和客户端都需要自己编写。
  > * Server类：定义两个事件循环组，创建ServerBootStrap，绑定到端口号上
  > * ServerInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0:接收消息，进行业务处理后，返回消息
  > * 自定义server的handler类，复写netty所提供的事件回调方法
  > * client类：定义一个事件循环组，连接到特定ip和端口号的服务器上
  > * ClientInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0:接收消息，进行业务处理后，返回消息
  > * 自定义client的handler类，复写netty所提供的事件回调方法
# 2 websocket的实现及原理分析
## 2.1 websocket本身是一种规范，这种规范实际上构成html5的一部分提出来的。解决http存在的一些致命的问题。
### 1.http是一种无状态的，基于请求和响应模式的协议。
    1）无状态是指请求之间是没有任何关系的，服务器也不会任务你第二次请求是同一个客户端发送过来的，单纯从协议本身，服务器也无法识别这一点。


  > * ServerInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0:接收消息，进行业务处理后，返回消息
  > * 自定义server的handler类，复写netty所提供的事件回调方法
  > * client类：定义一个事件循环组，连接到特定ip和端口号的服务器上
  > * ClientInitializer类，添加netty内置或自定义的处理器。在特定事件发生的时候，处理器的特定方法就会被执行。如channelRead0:接收消息，进行业务处理后，返回消息
  > * 自定义client的handler类，复写netty所提供的事件回调方法
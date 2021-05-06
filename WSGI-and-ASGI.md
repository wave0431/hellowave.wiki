WSGI和ASGI

###CGI
通用网关接口，common gateway interface/CGI
定义客户端和服务端的交流方式的程序
####例如：
	客户端发请求，根据HTTP协议web服务器将请求内容解析出来，计算后封装
	服务器返回一个HTML并且根据HTTP协议构建返回内容的相应格式
	涉及到TCP链接、HTTP原始请求、对应各式
	以上工作都是有CGI完成的

###WSGI
Web服务器网关接口， python Web Sever Gateway Interface/WSGI
为python定义的Web服务器和Web应用程序/框架之间的一种（简单而通用）的接口
WSGI就是python为了解决web服务端和客户端的通讯问题而生
####WSGI分为两部分：
	1、“服务器”或“网关”
	2、“应用程序”或"应用框架"
####WSGI中间件具有的功能：
	重写环境变量后，根据目标URL，将请求消息路由到不同的应用对象
	允许在一个进程中同时运行多个应用程序或者应用框架
	负载均衡和远程处理，通过在网络上转发请求和相应消息
	进行内容后处理

###总之，WSGI相当于基于Python以CGI为标准做一些拓展

###ASGI
异步网关协议接口
介于网络协议服务 和 Python应用之间的标准接口，能够处理多种通用的协议（HTTP、HTTP2、WebSocket）

WSGI主要针对HTTP风格的请求相应模型做的设计
但是越来越多的不遵循这种模式的协议逐渐成为Web变成的标准之一、例如：WebSocket

ASGI保持在一个简单的应用接口的前提下，提供允许数据能扣在任意的饰扣被任意应用进程发送和接受的对象。
并且同样描述了一个新的，兼容HTTP请求响应以及WebSocket数据帧的序列格式
允许这些协议能通过网络和本地socket进行传输，以及让不同的西药一被分配到不同的进程中

###WSGI和ASGI的区别
WSGI基于HTTP协议的，不支持WebSocket等
ASGI就为了解决这一问题
ASGI是WSGI的扩展。


node.js的核心代码libuv的核心是epoll，本仓库提供了epoll的c语言实现

1、gcc server.c -o server

2、gcc client.c -o client

3、./server

4、打开另一个窗口 ./client

客户端默认连接 127.0.0.1:3000。

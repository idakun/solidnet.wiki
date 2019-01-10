## 服务端

仅仅需要定义实现：

1. 具体的业务包，必须固定长度包头+包体的方式，从包头能得知包的长度。参见exampes/packet.go
2. 实现业务包的处理逻辑。参见examples/handler.go

服务端比较简单，仅仅实现两个命令字处理：

* 登录认证
* 获取服务端时间戳

```go
const (
	CLIENT_COMMAND_LOGIN_AUTH   = 0x1000 // 客户端认证请求
	SERVER_COMMAND_AUTH_SUCCESS = 0x1001 // 服务端回复认证成功
	CLIENT_COMMAND_TIME_REQ     = 0x1002 // 客户端请求当前时间
	SERVER_COMMAND_TIME_RESP    = 0x1003 // 服务端回复当前时间
)
```

具体处理：

```go
func NewHandler() solidnet.IHandler {
	h := &Handler{router: make(map[uint16]func(*Packet, solidnet.IClient) int)}
	h.RegisterRouter(CLIENT_COMMAND_TIME_REQ, h.HandleTimeReq)
	h.RegisterRouter(CLIENT_COMMAND_LOGIN_AUTH, h.HandleLoginAuth)
	return h
}

func (h *Handler) HandleTimeReq(packet *Packet, c solidnet.IClient) int {
	p := NewPacket()
	p.WriteBegin(SERVER_COMMAND_TIME_RESP, 0)
	p.WriteString(time.Now().Format("2006-01-02 15:04:05"))
	p.WriteEnd()
	c.Send(p.GetData())
	return 0
}

func (h *Handler) HandleLoginAuth(packet *Packet, c solidnet.IClient) int {
	authKey := packet.ReadInt32()
	var authSuccess int32
	if AUTH_KEY == authKey {
		// 设置客户端登录标记
		c.SetLoginFlag(true)
		authSuccess = 1
	}

	// 回复认证结果
	p := NewPacket()
	p.WriteBegin(SERVER_COMMAND_AUTH_SUCCESS, 0)
	p.WriteInt32(authSuccess)
	p.WriteEnd()
	c.Send(p.GetData())
	return 0
}
```

## 客户端

客户端主要用来做功能测试和并发量测试，可以建立一定数量的连接与服务端交互，具体参见examples/client.go

## 测试使用

1. 进入examples目录
2. 执行make
3. 在bin目录下生成服务端和客户端程序

进入bin目录，启动程序测试：

1. 执行 ./server 127.0.0.1:8000  启动服务端
2. 执行 ./client 127.0.0.1:8000 200 启动客户端
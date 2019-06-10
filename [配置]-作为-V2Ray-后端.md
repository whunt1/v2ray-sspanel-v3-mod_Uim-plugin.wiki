作为 V2Ray 后端支持 TCP、KCP、WS 等协议，所有用户共用一个端口，但节点需设置为只启用普通端口。

WS + TLS，TLS 由 Caddy 或者 Ngnix 提供，默认是 443 接口或者自己调整。

V2Ray 的 API 接口默认是 2333。

## 节点配置

添加一个节点。

节点地址的填写格式请查看下方。

节点类型为 V2Ray 或 V2Ray 中转。

单端口多用户启用 -> 修改为 -> 只启用普通端口。

## 节点地址

以下是节点地址的基本格式，参考于 [节点地址设置说明](https://github.com/NimaQu/ss-panel-v3-mod_Uim/wiki/v2ray-使用教程)。

> 没有CDN的域名或者IP;外部端口;AlterId;协议层;附加协议;额外参数

**目前逻辑：**

- 如果外部端口是 0 或者为空，则默认监听本地 127.0.0.1:inside_port (inside_port 下方有解释)
- 如果外部端口不是 0，则监听 0.0.0.0:外部端口，此时 inside_port 弃用。
- 默认使用 Caddy 来提供 TLS，控制代码不会生成 TLS 相关的配置。Caddyfile 可以在本项目的 Docker/Caddy_V2ray/ 文件夹中找到。
- Nat 节点如果需要使用 WS + TLS，则需要添加额外参数 outside_port=xxx。outside_port 是内部映射端口，建议内网和外网的两个端口数值一致。
- 若 outside_port **不存在**且端口为 0 或为空，则 PHP 端在生成订阅的时候会输出 port 为 443。
- 若 outside_port **存在**，则 PHP 端会在生成订阅时候使用 outside_port 覆盖 port **。

**额外参数：**

*额外参数使用 "|" 来分隔。*

- inside_port 为内部监听端口。
- outside_port 为内部映射端口，NAT 节点使用。
- path 为访问路径，当协议为 WS 时使用。
- host 当节点地址仅为 IP 指向时，用于定义 headers，当协议为 WS 时使用。
- server 用于当节点藏在 CDN 后时覆盖第一个地址。

**配置示例：**

```
// TCP 示例，请注意后面有两个分号
xxxxx.com;非0;16;tcp;;

// WS
xxxxx.com;10550;16;ws;;path=/v2ray|host=oxxxx.com

// WS + TLS (Caddy 提供)
xxxxx.com;0;16;tls;ws;path=/v2ray|host=Caddy tls的地址|inside_port=10550

// nat🐔 ws
xxxxx.com;非0;16;ws;;path=/v2ray|host=oxxxx.com

// nat🐔 ws + tls (Caddy 提供)
xxxxx.com;0;16;tls;ws;path=/v2ray|host=Caddy tls的地址|inside_port=10550|outside_port=11120

// 以下为 KCP 示例部分，支持所有 V2Ray 的 type：

// none: 默认值，不进行伪装，发送的数据是没有特征的数据包。
xxxxx.com;非0;16;kcp;noop;

// srtp: 伪装成 SRTP 数据包，会被识别为视频通话数据（如 FaceTime）。
xxxxx.com;非0;16;kcp;srtp;

// utp: 伪装成 uTP 数据包，会被识别为 BT 下载数据。
xxxxx.com;非0;16;kcp;utp;

// wechat-video: 伪装成微信视频通话的数据包。
xxxxx.com;非0;16;kcp;wechat-video;

// dtls: 伪装成 DTLS 1.2 数据包。
xxxxx.com;非0;16;kcp;dtls;

// wireguard: 伪装成 WireGuard 数据包(并不是真正的 WireGuard 协议) 。
xxxxx.com;非0;16;kcp;wireguard;
```
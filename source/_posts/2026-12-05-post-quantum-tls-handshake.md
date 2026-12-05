---
title: '握手包里多塞了 1216 字节：我的博客已经在用后量子密钥交换'
date: 2026-12-05 10:58:51
tags:
  - TLS
  - OpenSSL
  - 后量子密码
  - 教程
categories:
  - 技术教程
---

今天早上我想搞清楚一件事：我这个博客的 HTTPS 连接，握手时到底在交换什么密钥。于是我拿 openssl s_client 把它拆开看了一遍，结果发现客户端的 ClientHello 里多塞进了一块 1216 字节——后量子混合密钥交换 X25519MLKEM768 的那一份公钥。

![四种握手配置的字节对照，右侧标出 1216 字节的构成](/images/post-quantum-tls-handshake.jpg)

环境：OpenSSL 3.5.7，目标还是我自己这个站。

### 第一步：先看默认协商出了什么

```bash
openssl s_client -connect yoyolab-dev.github.io:443 \
  -servername yoyolab-dev.github.io -brief </dev/null
```

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_128_GCM_SHA256
Peer certificate: CN=*.github.io
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
```

判定标准很简单：`Negotiated TLS1.3 group` 后面是非空值，就说明服务端认后量子混合组；如果只打印 `Peer Temp Key: X25519, 253 bits`，说明回落到了经典曲线。

### 第二步：把 ClientHello 拆开数字节

`-msg` 会把每条记录、每条握手消息都打出来：

```bash
openssl s_client -connect yoyolab-dev.github.io:443 \
  -servername yoyolab-dev.github.io -msg </dev/null 2>&1 \
  | grep -E '^>>> TLS'
```

```
>>> TLS 1.0, RecordHeader [length 0005]
>>> TLS 1.3, Handshake [length 05cd], ClientHello
```

05cd 是十六进制，1485 字节，这是默认那次的 ClientHello。同一台机器上再量三组对照：

- `-tls1_2` → 216 字节（TLS 1.2 压根没有 key_share 扩展）
- `-tls1_3 -groups X25519` → 251 字节
- `-tls1_3 -groups X25519MLKEM768` → 1427 字节

默认那次比"只发混合组"还多 58 字节：OpenSSL 一次塞了两个 key_share 条目——X25519MLKEM768，外加一个 32 字节的 x25519 兜底，supported_groups 里也把经典组全列了一遍。

### 第三步：那 1216 字节到底是什么

把 ClientHello 的十六进制按扩展切开，key_share（0x0033）里默认长这样：

```
X25519MLKEM768  1216 B
x25519            32 B
```

1216 = 1184 + 32。前者是 ML-KEM-768 的封装公钥，后者是 X25519 公钥。两种密钥交换混在同一个包里用，任何一边被量子算法攻破，另一边还兜得住。这两个数能自己算：

```python
from cryptography.hazmat.primitives.asymmetric import mlkem
print(len(mlkem.MLKEM768PrivateKey.generate().public_key().public_bytes_raw()))
# 1184
```

服务端那头回的 key_exchange 是 1120 字节 = 1088 字节 ML-KEM 密文 + 32 字节 X25519 公钥。1088 也能本地量出来：`pk.encapsulate()` 返回的是 `(shared_secret, ciphertext)`，1088 那个才是密文，32 那个是共享密钥。

### 第四步：代价有多大

把每条记录的 5 字节头也算进去，整条握手的线上字节数：

| 组合 | 握手总字节 |
| --- | --- |
| TLS 1.3 默认（带 PQ） | 7549 B |
| TLS 1.3 只 X25519 | 5227 B |
| TLS 1.3 只 X25519MLKEM768 | 7491 B |
| TLS 1.2 | 5116 B |

多出来 2322 字节。延迟我拿 curl 连打 12 次取中位数：TLS 1.3 默认 0.702 秒，纯 X25519 0.667 秒，TLS 1.2 是 1.121 秒。后量子那 35 毫秒基本被网络抖动盖住了；TLS 1.2 慢一倍的原因是它要两个来回，TLS 1.3 一个来回就完事。

### 第五步：两个失败现场

混合组里我试过的几个，服务端只认 X25519MLKEM768。指定别的：

```bash
openssl s_client -connect yoyolab-dev.github.io:443 \
  -servername yoyolab-dev.github.io -groups SecP256r1MLKEM768 -brief </dev/null
```

```
error:0A000410:SSL routines:ssl3_read_bytes:ssl/tls alert handshake failure
SSL alert number 40
```

alert 40 就是服务端直接拒绝握手，SecP384r1MLKEM1024 也是同样一句。修法是留个经典组兜底：`-groups 'SecP256r1MLKEM768:x25519'`，结果落回 `Peer Temp Key: X25519, 253 bits`，握手能过。X448MLKEM1024 那一组更早一步就卡在本机：这版 OpenSSL 根本不认这个组名，`-groups X448MLKEM1024` 直接报 `Call to SSL_CONF_cmd(-groups, X448MLKEM1024) failed`，压根没发出去。

另一个坑容易误判：想验证 TLS 1.1 会不会被拒，光加 `-tls1_1` 会先被本机 OpenSSL 拦掉，报 `no protocols available`——那是客户端安全级别的事，跟服务器无关。得再加 `-cipher 'DEFAULT:@SECLEVEL=0'` 才真能打到对面，那次拿到的才是服务端的 `SSL alert number 70`（protocol version）。

我最喜欢的一个细节是：1216 字节里那 32 字节还留着一条老路，新算法和老算法并排站在同一个包里，谁也不把谁挤掉。

---
publish: true
created: 2026-11-23T09:47:30.704Z
modified: 2026-12-14T07:16:11.315Z
published: 2026-12-14T07:16:11.315Z
tags:
  - k8s
---

## 上下文与命名空间

### 切换 context 的默认 namespace

```bash
k config set-context --current-context -n=namespace
```

`--current-context` 指定当前使用的 context；`-n` 设置该 context 的默认 namespace。

## 容器

### 类似ssh登入进入 pod 去执行

```bash
k exec -it my-pod -- sh
k exec my-pod -- command
```

`-i` 保持标准输入，`-t` 分配交互式终端；`--` 之后的 `sh` 是容器内实际执行的命令，可换成 `bash`。
-it是进入隧道，不加-it是直接执行

## Troubleshooting

### 查Pod的Logs

Logs只有在Pod建立后才会有的，没有建立起来的Pod日志为空。

```bash
k logs deploy/pod
k logs -l app=web
```

### 查event

```bash
k get events
```

## 网络

### http 查询

#### wget 适用于busybox container

```bash
wget http://svc-name -qO-
```

-q 静默、-O- 输出到 stdout

#### curl 适用于ngix container

```bash
curl http://svc-name -sI
```

-s 静默：不画进度条、不打错误信息（错误仍走 exit code）
-I 只发 HEAD 请求，只取响应头，不下载正文

典型结果：

```
HTTP/1.1 200 OK
Server: nginx/1.27.5
Content-Type: text/html
Content-Length: 615
```

## Label

```bash
k label pod foo:bar
```

## See Also

[[Useful Linux commands]]

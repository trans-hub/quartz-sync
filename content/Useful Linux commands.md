---
publish: true
created: 2026-11-01T07:58:57.338Z
modified: 2026-12-16T13:12:25.966Z
published: 2026-12-16T13:12:25.966Z
tags:
  - linux
---

## After pipeline |

### grep 搜索文件内容

```bash
grep -n "keyword" -A -B -C
```

`-n` 显示匹配行行号；`-A` 匹配行之后 N 行；`-B` 匹配行之前 N 行；`-C` 前后各 N 行。
`-i` 不区分大小写
`-E`正则
`-r` recursive

可以直接搜索文件，不一点要after pipeline

### sed 按行提取内容

```bash
sed -n '45,50p'
```

`-n` 关闭默认输出，只输出 `p` 指定的行；`'45,50'` 为行号范围。

## 网络

### 端口扫描

```bash
nc -vz <ip> <port>
```

-v verbose，-z检查完结束，不干别的了

## Vi

```bash
/word
```

Search forward

```bash
?word
```

Search backward

- `n` — jump to the **next match** (same search direction).
- `N` — jump to the **previous match** (reverse direction).

## Misc

```bash
clear
```

Cleanup window

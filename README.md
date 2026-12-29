# WCT OS Apps

WCT OS 2.0 的独立应用商店与 `.wctapp` 应用包仓库，采用自研 WCT App 架构（WCTAPP 1 + WCT App Script v1），由内核内置的 WCT App Runtime v1 运行。

- 商店页面：https://aqtwWCT95.github.io/WCT-OS-Apps/
- 主系统仓库：https://github.com/aqtwWCT95/WCT-OS-2.0
- 许可证：AGPLv3

## 目录结构

```
index.wct              应用索引（WCTSTORE1）
index.html             应用商店网页
packages/*.wctapp      应用包（UTF-8 纯文本）
```

## 在 WCT OS 2.0 中使用

```
app search
app install hello
app list
app info hello
app run hello
app update
app remove hello
app source
```

应用会安装到 ramfs 的 `/apps/<id>.wctapp`，并随 `store_poll()` 同步写入 FAT32 的 `/WCTUSER`，重启后保留。也可以双击桌面或文件管理器里的 `.wctapp` 文件直接启动。

## 应用源

WCT OS 2.0 当前网络栈是纯 HTTP（无 TLS），所以默认使用纯 HTTP 镜像：

- 默认：`http://raw.githack.com/aqtwWCT95/WCT-OS-Apps/main/`
- 回退：`http://api.allorigins.win/raw?url=https%3A%2F%2FaqtwWCT95.github.io%2FWCT-OS-Apps%2F`

如果网络访问不稳定，可以把本仓库放到任意 HTTP 服务器（如 `python -m http.server 8080`），然后在系统里执行：

```
app source http://192.168.1.5:8080/
```

恢复默认：`app source default`。

## .wctapp 包格式

包由 `WCTAPP 1` 元数据、`---` 分隔行、脚本体组成：

```
WCTAPP 1
id=hello
name=Hello WCT
version=1.0.0
author=aqtwWCT95
desc=...
icon=H
color=38BDF8
bg=0B1220
---
clicks = 0
draw:
clear 0B1220
heading 28 24 "Hello WCT" 7DD3FC 2
button 28 200 210 46 "点我 +1" inc accent
text 28 268 "点击次数: {clicks}" FBBF24
wait
goto draw
inc:
clicks += 1
goto draw
```

`index.wct` 每行格式：

```
app|id|name|version|author|desc|file|size|fnv|icon|color|tag
```

`size` 是字节数，`fnv` 是 32 位 FNV-1a（十六进制），内核下载后校验一致才安装。

## 应用列表

| id | 名称 | 简介 |
|----|------|------|
| hello | Hello WCT | 入门示例：变量与按钮交互 |
| counter | 计数器 | 步长切换、条件分支 |
| colorlab | 配色实验室 | 多套配色与 clear/rect/button |
| clock | 桌面时钟 | 每秒刷新，`{time}`/`{date}`/`{uptime}` |
| calc | 迷你计算器 | 四则运算、状态与除零处理 |
| guess | 猜数字 | 1~100 猜数字，按钮/键盘输入，7 次机会 |
| rps | 石头剪刀布 | 与电脑随机猜拳，统计胜负平 |
| slots | 幸运老虎机 | 三数字摇奖，积分 + 大奖/小奖 |
| dice | 骰子比大小 | 押大押小，双骰子总和判定 |
| mole | 打地鼠 | 30 秒鼠标点击反应小游戏 |

游戏包额外使用了运行时内置变量 `rand`（xorshift32 伪随机数）与 `clicked`（点击事件标记），无需任何外部依赖。

## 添加新应用

1. 在 `packages/` 新建 `<id>.wctapp`（可直接参考现有包）。
2. 在 `index.wct` 增加一行，填写实际字节数和 FNV-1a。
3. 提交并推送；必要时让默认 HTTP 镜像刷新缓存。

FNV-1a 32 位计算：

```python
h = 2166136261
for b in data:
    h ^= b
    h = (h * 16777619) & 0xFFFFFFFF
```
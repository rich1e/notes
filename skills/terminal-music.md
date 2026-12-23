---
title: 终端中播放本地音乐（macOS）
category: skills
tags:
  - macos
  - cli
  - tools
summary: 用 macOS 内置的 afplay + shell 函数实现终端随机播放本地音乐，支持关键字（grep 正则）检索、切歌、暂停、继续、自动续播。
sources:
  - http://idle.systems/posts/terminal_music.html
created: 2026-06-29
updated: 2026-12-23T10:00:35Z
tier: peripheral
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照原文（idle.systems，2018-04-10）逐函数核对通过；修正 m() 里只在 zsh 能解析的 &; 写法，补上原文迭代路径与实测到的限制"
base_confidence: 0.85
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
relationships:
  - target: "[[skills/tmux]]"
    type: related_to
---

# 终端中播放本地音乐（macOS）

macOS 内置 `afplay` 命令行音频播放器，无需安装第三方软件。原文（2018-04-10）的说法是：macOS 上本来就有个命令行播放器叫 `afplay`，用法就是 `afplay` 后面加文件名。

## 完整 .zshrc 配置

将以下函数加入 `~/.zshrc`，音乐文件放在 `~/Music/` 目录：

```sh
BYel='\e[0;33m'

# 核心播放函数（随机 + 关键字检索 + 自动续播）
function music_by_keyword() {
    m_path=~/Music/
    keyword="."                          # 默认播放所有歌曲
    if [ -n "$1" ]; then
        keyword="$1"
    fi

    song_num="$(ls $m_path | grep -i -e $keyword | wc -l)"
    while [ 1 ]; do
        dummy1=$((RANDOM))
        timestamp=$(date +%s)
        dummy=$(($dummy1*$timestamp))
        song_index=$(($dummy%$song_num+1))

        song="$(ls $m_path | grep -i -e $keyword | sed -n "$song_index"p)"
        echo -e "${BYel}$song"
        afplay "$m_path$song"            # 不加 & —— 等歌播完再播下一首
        wait
    done
}

# 对外暴露的命令
function m() {   music_by_keyword $1 &   }   # 后台启动，支持关键字
function n() {   # 切歌（下一首）
    pid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $2}')"
    kill -INT $pid
}
function mm() {  # 完全停止
    pid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $2}')"
    ppid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $3}')"
    kill -INT $ppid && kill -INT $pid
}
function ms() {  # 暂停
    pid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $2}')"
    ppid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $3}')"
    kill -TSTP $pid && kill -TSTP $ppid
}
function mc() {  # 继续播放
    pid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $2}')"
    ppid="$(ps -ef | grep afplay | grep -v grep | head -1 | awk '{print $3}')"
    kill -CONT $pid && kill -CONT $ppid
}
```

## 使用方式

| 命令 | 效果 |
|------|------|
| `m` | 随机播放 `~/Music/` 下所有歌曲（后台，自动续播） |
| `m beatles` | 播放文件名包含 "beatles" 的歌曲（关键字是 grep 正则） |
| `n` | 切到下一首 |
| `mm` | 完全停止 |
| `ms` | 暂停 |
| `mc` | 继续播放 |

## 设计要点

- **随机性**：`$((RANDOM * timestamp % song_num))` 避免连续切歌时随机性退化为顺序播放；原文说只用 `$((RANDOM))` 也可以，乘时间戳纯属个人偏好
- **关键字即正则**：`grep -i -e $keyword` 意味着关键字可以是任意正则；每次播放都临时生成一张「满足关键字的歌单」
- **后台运行**：整个 `music_by_keyword` 函数后台运行（`m()` 里 `music_by_keyword $1 &`），当前终端仍可继续工作
- **自动续播**：`while [ 1 ]` 循环 + `wait` 实现播完自动播下一首；原文强调循环内的 `afplay` **不能**加 `&`，否则 `wait` 失效，所以改成整个函数后台
- **跨终端控制**：通过 `ps` 找到 `afplay` PID，可在任意终端窗口执行 `n`/`mm`/`ms`/`mc`

## 原文的迭代路径（2018-04-10）

1. 只随机播一首：`ls | wc -l` 数歌、`timestamp % song_num` 取索引、`afplay` 播放
2. `afplay` 加 `&` 后台，避免为听歌单开一个终端
3. 加 `n()`：`ps -ef | grep afplay` 找 PID，`kill -INT` 跨终端切歌（`fg` 只能回到原终端）
4. 修随机性：连续切歌时时间戳变化小、又按文件名排序，改成 `$((RANDOM))` 乘时间戳
5. 加关键字检索：第 2 步和第 4 步各插一个 `grep -i -e $keyword` 过滤器
6. 自动续播：`while` 死循环 + `wait`，函数改名 `music_by_keyword`，用 `m()` 包一层后台
7. 用 `kill` 信号扩展出终止 / 暂停 / 继续

## 已知限制

- **文件名含空格会坏**：`ls $m_path` 与 `grep -i -e $keyword` 都没加引号 ^[inferred]
- **关键字无匹配时除零**：`song_num` 为 0 时 `$((dummy % 0))` 报错 ^[inferred]
- **多播放器会控错**：`ps -ef | grep afplay | head -1` 只取第一个 afplay 进程 ^[inferred]
- **`&;` 只在 zsh 能解析**：本页旧版写成 `music_by_keyword $1 &;`，本轮实测 zsh 接受、bash 与 sh 报 syntax error；已改回原文写法 `music_by_keyword $1 &`
- **`ms` 命名与信号不符**：原文注释写 music stop，实际发的是 `TSTP`（暂停）；真正终止是 `mm`

## 相关页面

- [[skills/tmux]] — 结合 tmux 可以专开一个 pane 显示当前播放状态

---
title: "在 shell 里实现 loader"
category: skills
tags:
  - cli
  - shell
  - skill
  - tmux
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T08:56:06Z
summary: "用 kill -0 轮询 PID + printf '\\r' + 帧数组实现零依赖 loader；适合长命令，代价是无进度、无法感知退出码之外的失败。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.65
provenance:
  extracted: 0.8
  inferred: 0.18
  ambiguous: 0.02
relationships:
  - target: "[[concepts/terminal-carriage-return-animation]]"
    type: derived_from
  - target: "[[concepts/appearance-based-process-completion-detection]]"
    type: related_to
  - target: "[[skills/tmux]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# 在 shell 里实现 loader

> 不装 Node 也能有加载动画：一个 `while kill -0` 循环 + `printf '\r'` + 帧数组就够了。

## 做法

README 的 Oh My Zsh 示例 [[entities/cli-loaders]]：

```bash
function start_loader() {
  local keyframes=(YOUR_COPIED_KEYFRAMES)
  local speed=0.1
  local pname=$1

  while kill -0 "$pname" 2>/dev/null; do
    for frame in "${keyframes[@]}"; do
      printf "\r%s " "$frame"
      sleep $speed
    done
  done

  printf "\r%s\n" "Done!"
}

(sleep 5) &
start_loader $!
```

## 三个关键点

1. **`kill -0 $pid` 只测「进程还在不在」**，不发信号；返回 0 表示存在 [[skills/cli-loader-in-shell]] ^[inferred]。
2. **`printf "\r%s"` 覆盖当前行**，机制与 Node 版相同 [[concepts/terminal-carriage-return-animation]]。
3. **`sleep 0.1` 决定帧率**；10 帧/秒对终端足够，但对 CPU 有一定唤醒开销 [[skills/cli-loader-in-shell]] ^[inferred]。

## 边界

- **拿不到退出码**：`kill -0` 只告诉你进程结束了，不知道成功还是失败；需要 `wait $pid; echo $?` 才能拿退出码 [[skills/cli-loader-in-shell]] ^[inferred]。
- **帧宽不一致会残留**：短帧覆盖长帧时尾部会留下字符 [[concepts/terminal-carriage-return-animation]]。
- **日志会打断动画**：后台任务的 stdout 若也写到同一终端，会和 loader 抢行 [[concepts/terminal-carriage-return-animation]]。
- **不是 TTY 时无意义**：重定向到日志文件只会得到一堆 `\r` 拼接的帧 [[skills/cli-loader-in-shell]] ^[inferred]。

## 与 tmux 场景的关系

在 tmux 里做「任务完成通知」时，loader 只解决「还在跑」的可见性；「什么时候跑完」仍要靠轮询或外观检测 [[concepts/appearance-based-process-completion-detection]]。tmux 的 pane 操作与状态栏是另一套可见性工具 [[skills/tmux]]。

## Related

- [[concepts/terminal-carriage-return-animation]] — `\r` 渲染机制
- [[concepts/appearance-based-process-completion-detection]] — 如何检测进程结束
- [[skills/tmux]] — tmux 里的可见性工具
- [[skills/cli-loaders-usage]] — Node 版用法

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders

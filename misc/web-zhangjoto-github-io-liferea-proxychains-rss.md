---
title: "Liferea 订阅被墙 RSS — 把 feed 来源设为命令输出"
category: misc
tags:
  - cli
  - shell
  - linux
sources:
  - "https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html"
source_url: "https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "Liferea 的 feed 类型不止 URL,还可以是命令输出或本地文件 —— 因此被墙的 RSS 源可改用 proxychains -q curl 取源,无需开启全局 HTTP 代理。"
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.8
  inferred: 0.15
  ambiguous: 0.05
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: "2026-10-21"
---

# Liferea 订阅被墙 RSS — 把 feed 来源设为命令输出

> Liferea 的 feed「来源类型」除 URL 外,还接受**命令输出**和**本地文件**。凡是命令行能拿到内容的源,都能喂给阅读器 —— 这是逐源代理而非全局代理的路子。

## 问题

Liferea 支持 HTTP 代理,但两个原因让它不适用:作者偏好 socks5 代理(与 HTTP 代理不兼容),且被墙的源只是少数,不值得开全局代理。

以 `All commands` 为例:

```bash
curl http://feeds2.feedburner.com/Command-line-fu
# → 等很久后连接超时

proxychains curl http://feeds2.feedburner.com/Command-line-fu
# → 1 秒内返回完整 xml 文档
```

地址被墙,这一点已确定。

## 做法

**Feed → 属性 → 来源选项卡**:

- 来源类型选「命令」
- 「源」输入栏填:

```
proxychains -q curl http://feeds2.feedburner.com/Command-line-fu
```

`-q` 用于抑制 proxychains 自身的输出,避免干扰命令的标准输出 —— **命令执行结果必须输出到 stdout**,否则 Liferea 拿不到内容。

## 推广

这个特性的价值不限于翻墙:凡是需要绕过 fetcher 限制的场景都适用 —— 需要自定义 header、需要先跑脚本预处理、需要用非 HTTP 客户端(wget / aria2 / 自写脚本)取源、需要在取源前注入鉴权。

同类思路在其他工具里也常见:把「取源」与「消费」解耦,让消费者接受任意生产者 ^[inferred]。

## 扩展

文中提到有人用同一特性订阅自己的 Gmail 收件箱。墙内场景需同样记得加代理。

## Related

- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]] —— 同一篇文章的另一主题(tmux set-hook)
- [[skills/tmux]] —— 该源里另一处提到 proxychains 的页面

> [!note] vault 内暂无邻近页面
> Liferea / RSS 阅读器 / proxychains 在本 vault 中没有既有页面。此处**刻意不建 stub** ——
> 该源作者用 Liferea 未必代表 vault 主人的工具栈,为一个可能用不到的工具建实体页是填充而非知识。
> 本页目前的入链来自 [[skills/tmux]],不会成为孤儿页。若日后 RSS 订阅相关积累到 3 篇以上,
> 值得回头提炼一个「取源与消费解耦」的 concept 页。

## Sources

- [tmux 桌面通知机制仍然是偏弱的解决方案](https://zhangjoto.github.io/tmuxzhuo-mian-tong-zhi-ji-rssyuan-bei-qiang-de-jie-jue.html) —— 「Liferea 订阅被墙 RSS 源的设置」一节,2026-10-21 抓取(defuddle 抽取,5.9KB)
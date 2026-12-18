---
title: "旧异常分数退场后：如何迁移 Bot Management 的判断依据"
published: 2026-12-18
category: "网络"
tags: ["Cloudflare","Bot Management","日志分析","迁移验收"]
draft: false
pinned: false
comment: true
description: "Cloudflare 已退役 Enterprise Bot Management 的旧版 Anomaly Detection 引擎。影响不只是一个分数来源消失：旧规则仍会运行，但曾依赖分数 1 的判断可能需要重新校准。本文拆解变更边界，并给出用 Security Analytics 与 Logpush 检查流量、评估阈值和分阶段验收的操作路径。"
image: "https://developers.cloudflare.com/changelog/post/2026-12-18-anomaly-detection-retired/og.png?v=ce0f5a3f35bf4ef7"
---

Cloudflare 在 2026 年 12 月 18 日宣布，Enterprise Bot Management 的旧版 Anomaly Detection 引擎退役。最容易误读这条变更的方式，是把它理解成“机器人检测停止了”；更准确的说法是：一个旧分数来源不再产生基于基线的 Anomaly Detection 分数，而现有安全规则、仪表盘和 Logpush 作业仍继续工作。新版行为检测使用的 `Anomaly detection (Behavioral Analysis)` 分数来源仍然保留。

这两句话之间，藏着运维上真正需要处理的事：配置和日志出口可能都还正常，但依赖旧分数含义的策略与报表可能已经不再表达原来的判断。迁移的重点不是修复一个失效服务，而是确认哪些规则把“分数为 1”当作旧引擎的信号，并重新评估这些规则面对新分数时的行为。

## 先把变化限定在分数来源

Bot Management 的决策链可以粗略拆成三个层次：检测引擎产生信号，信号形成 Bot score 及其来源，安全规则再按这些字段执行动作。Cloudflare 的公告明确了这次变化落在哪一层：旧版引擎不再提供基于基线的 Anomaly Detection 分数；不是说所有 Bot Management 检测、规则或日志功能都一起关闭。

这一边界很重要。已有规则、仪表盘和 Logpush 作业继续工作，不等于每条规则命中的语义完全不变。比如，某条规则过去把 `Bot score = 1` 当作旧异常检测引擎的结果；退役后，原本拿到这个分数的流量可能转而获得机器学习分数，范围为 2 到 99。与此同时，其他引擎（例如 Heuristics）仍可能给出分数 1。因此，“分数 1”不再能单独证明流量来自已退役的旧引擎，也不能据此把所有分数为 1 的请求一概放行或拦截。

需要保留的另一个区分是：公告所说的旧版 Anomaly Detection，与新版行为检测中的 `Anomaly detection (Behavioral Analysis)` 不是同一个应被一并清除的来源。把所有名称中带有 Anomaly 的字段或规则一起删除，反而可能误伤仍在使用的行为检测能力。变更评估应以分数来源字段和规则条件为准，而不是只按名称做全局替换。

## 谁需要优先排查

公告把需要采取行动的范围限定得较窄：曾在某个 zone 启用旧版引擎、且没有启用 Auto-update machine learning 的 Enterprise Bot Management 客户，可能需要调整配置。这里有两个条件，检查时都不能省略。只查找是否存在 Bot Management，并不能说明 zone 曾启用旧引擎；只检查 Auto-update 开关，也不能说明相关流量或规则依赖旧分数。

建议先盘点 zone，而不是直接改阈值。对每个相关 zone 记录三件事：是否曾启用旧版引擎；Auto-update machine learning 当前是否开启；规则或告警是否使用旧来源或 `Bot score = 1`。对照 Security Analytics 中的 Bot score source 和 Bot score，同时检查 HTTP 请求日志中的 `BotScoreSrc`、`BotScore` 字段。这样能把“配置可能受影响”与“实际仍能观察到相关流量”区分开。

对于 JSON Lines 格式的 Logpush 文件，可以先用 `jq` 查找公告指定的旧来源与分数组合：

```bash
jq -c 'select(.BotScoreSrc == "Anomaly detection" and (.BotScore | tostring) == "1")' requests.jsonl
```

这条命令只用于筛选日志记录，不会更改任何策略。若要比较不同时间窗口中的分数来源与分数组合，可以分别保存变更前后的日志，再执行：

```bash
jq -r '[ (.BotScoreSrc // "(missing)" | tostring), (.BotScore // "(missing)" | tostring) ] | @tsv' requests.jsonl \
  | sort | uniq -c | sort -nr
```

按相同字段分组，能看出分数分布是否变化，也能发现日志中缺失字段的情况。比较时应尽量使用口径一致的时间窗口，并记录文件覆盖的 zone 与时间范围；如果采集存在过滤或样本并不完整，这份统计只能说明已收集日志的分布，不能直接代表全部请求。

## 调整配置不等于验证结束

对符合公告条件的 zone，Cloudflare 给出的配置方向是开启 Auto-update machine learning，使 zone 自动接收最新的 Adaptive Intelligence 更新。操作后仍要验证两个不同问题：配置是否符合预期，以及依赖 Bot score 的业务策略是否仍符合预期。前者检查 Security > Settings > Bot Management > Configurations 中的开关状态；后者要回到规则条件、动作和真实流量的观察结果。

适合的验收路径是先读、再改、再观测。先导出或记录当前规则条件、动作和分数来源相关配置，留存变更前的请求分布；然后逐个确认受影响的 zone 和开关状态；完成配置调整后，在 Security Analytics 和 HTTP 请求日志里观察来源及分数变化，再核对相关规则的匹配情况。观察结果要与实际请求样本、业务影响和规则动作一起看，不能因为仪表盘有数据就认为策略已正确迁移。

阈值调整尤其需要谨慎。若旧策略把分数 1 视作旧引擎的信号，而这部分流量现在获得 2 到 99 之间的机器学习分数，原规则可能不再覆盖原来的流量；但直接扩大分数范围，又可能把其他检测引擎的结果一并纳入。公告指出 Heuristics 等其他引擎仍会给出分数 1，这恰好说明单一分值并不等于单一来源。应当先查清规则中使用的是 Bot score、Bot score source，还是两者组合，再依据实际流量逐条评估，而不是全局替换数字。

## 容易误判的三个边界

第一，旧规则继续工作，不代表旧条件仍然能命中同一批请求。规则执行机制没有中断，与输入信号分布变化，是两回事。验收时应检查命中和动作，而不只是确认规则仍处于启用状态。

第二，看到分数 1，也不能据此断定旧版引擎仍在运行。分数来源字段和分数值应联合查看；旧来源筛选可以用于识别公告所描述的流量，但其他引擎也可能给出相同分值。若查询结果为空，也只能说明当前所检查的日志窗口未发现该组合，不能据此证明所有 zone 都没有旧依赖。

第三，开启 Auto-update 是公告建议的配置动作，不是业务效果的自动验收。机器学习分数范围变化后，原有阈值的召回范围、误拦截风险和告警数量都值得观察。现有材料没有提供适用于所有网站的统一阈值，也没有给出自动调整规则的通用公式；因此不能从分数范围直接推导一套可照搬的拦截策略。

## 把迁移结论写成可复核记录

一次可审查的收尾，至少要回答：哪些 zone 被纳入排查，旧引擎是否曾启用，Auto-update 当前状态是什么，哪些规则使用了相关字段，变更前后同口径日志中的来源和分数分布如何，以及调整后规则动作是否符合预期。未发现旧来源流量、尚未核实配置、以及确认无需操作，应当是三个不同结论，不能写成同一个“已完成”。

这次退役带来的工程提醒是：分数不是策略本身，分数来源也不是可忽略的标签。只看数值会把不同引擎的判断压成一个难以解释的阈值；只看配置是否还开着，则会忽略输入分布已经变化。更稳妥的做法，是把来源、分数、规则动作和观测窗口作为一条证据链来验收。引擎退役并不必然要求重写所有规则，但凡是把旧分数当作稳定契约的规则，都需要重新证明它仍然覆盖预期流量、没有扩大到不该处理的对象。

## 参考资料

- [Bots - Legacy Anomaly Detection engine retired for Bot Management](https://developers.cloudflare.com/changelog/post/2026-12-18-anomaly-detection-retired/)
- [github.com](https://github.com/cloudflare/cloudflare-docs)

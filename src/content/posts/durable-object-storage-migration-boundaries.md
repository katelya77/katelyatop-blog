---
title: "升级不可逆时，回滚策略必须改写：拆解 Pi 1.8 的 Durable Object 存储边界"
published: 2026-12-09
category: "DevOps"
tags: ["Cloudflare Workers","Durable Objects","版本升级","数据迁移","回滚策略"]
draft: false
pinned: false
comment: true
description: "Cloudflare Agents SDK 的 Pi 1.8 升级会改变 Durable Object 中的会话数据格式，旧版本无法读取新格式。本文从格式迁移、operationId 兼容性与 Preview 隔离出发，整理一套可执行的升级验证流程，并说明为什么出现故障时，回滚可能不再是安全选项。"
image: "https://developers.cloudflare.com/changelog/post/2026-12-08-pi-harness-pi-1-8/og.png?v=3c4fe828a5ac254a"
---

升级一个依赖持久化状态的运行时，最危险的假设往往是：“新版本出了问题，就部署回旧版本。”这个假设只有在新旧版本能互相读取数据时才成立。

Cloudflare 在 2026 年 12 月 8 日的 Agents SDK 升级说明中，明确指出 Agents SDK v0.35.1 使用 Pi 1.8；Durable Object 首次在 Pi 1.8 上启动时，会改变对象中会话数据的格式。Pi 1.6 无法打开新格式，因此回退到使用 Pi 1.6 的 Agents SDK 0.34，可能导致 Durable Object 无法启动。这不是普通的依赖升级，而是一次会改变持久化状态兼容性的迁移。

## 先判断升级改了什么：代码，还是持久化格式

可以把一次运行时升级拆成三层：应用代码、运行时行为、持久化数据格式。前两层的回退通常可以靠重新部署旧代码处理；第三层不同。只要新版本已将数据写成旧版本无法解析的格式，旧版本就不再是有效的恢复路径。

Pi 1.8 的风险点在于“首次启动”。它不是等到某个业务请求显式执行迁移时才开始变化：首次在 Pi 1.8 上启动的 Durable Object 会更新其会话数据格式。更新完成后，旧运行时不能打开新格式。于是，部署版本和对象状态之间形成了方向性的关系：旧状态可能被新版本读取并升级，但升级后的状态未必能被旧版本读取。

工程上应把这类变化视为一次数据迁移，而不是单纯的应用发布。发布计划需要回答两个问题：新版本启动后会对哪些持久化对象产生影响？如果新版本启动成功但业务验证失败，修复路径是什么？如果答案仍然只是“回滚”，就还没有处理格式兼容性。

## operationId 是迁移门槛，不只是参数校验

升级说明还列出了一个容易藏在历史数据里的兼容问题：Pi 1.8 会拒绝空字符串、含孤立代理项或 NUL 字符的 `operationId`，并抛出 `StorageRequestError`；Pi 1.6 曾接受这些值。若对象里已经保存了带孤立代理项或 NUL 的 `operationId`，Pi 1.8 无法将它转换为新格式，该对象会在 Agents SDK v0.35.1 上启动失败。

这类问题不一定能靠“新请求都校验过了”解决。新输入校验只能保护未来写入，不能证明已有持久化数据干净。上线前应分别检查两类数据：应用将要写入的 `operationId`，以及已有对象中历史遗留的值。后者应通过应用已有的数据访问与诊断方式检查；升级说明没有提供可通用于所有项目的存储枚举命令，因此不应假设某条 CLI 命令就能完整扫描对象内部状态。

下面的 Node.js 检查器可用于验证应用侧即将写入的字符串。它只覆盖升级说明明确列出的空值、NUL 和孤立代理项风险，不代表能读取或修复 Durable Object 中已经持久化的数据。

```js
function hasLoneSurrogate(value) {
  for (let i = 0; i < value.length; i++) {
    const code = value.charCodeAt(i);
    if (code >= 0xd800 && code <= 0xdbff) {
      const next = value.charCodeAt(i + 1);
      if (!(next >= 0xdc00 && next <= 0xdfff)) return true;
      i++;
    } else if (code >= 0xdc00 && code <= 0xdfff) {
      return true;
    }
  }
  return false;
}

function isPi18OperationIdValid(value) {
  return typeof value === "string" &&
    value.length > 0 &&
    !value.includes("\\0") &&
    !hasLoneSurrogate(value);
}

for (const value of ["task-42", "", "bad\\0id", "\\ud800", "emoji-🙂"]) {
  console.log(JSON.stringify({ value, valid: isPi18OperationIdValid(value) }));
}
```

将代码保存为 `operation-id-check.mjs` 后运行 `node operation-id-check.mjs`，可以验证检查器对样例的判断。正式接入时，更重要的是在应用实际生成 `operationId` 的边界调用校验，并让失败显式阻断写入，而不是把非法值悄悄替换成空串或随机默认值。这样只能降低新增脏数据的风险；历史数据仍要单独盘点。

## Preview 的价值：用同一份候选状态验证升级

Cloudflare 给出的验证路径不是只创建一个空 Preview 看看能否启动。每个 Preview 有独立的 Durable Object 命名空间和存储；在同一个 Preview 中，存储会跨部署保留。因此，可以先把当前版本部署到一个 Preview 并使用它，让该 Preview 中产生状态；然后再向同一个 Preview 部署升级版本，验证已有状态下的启动与业务流程。生产对象仍留在原有格式，且测试覆盖了“有历史状态”的情形。

这条顺序本身就是验证设计的关键：

1. 选择专用 Preview，确认它使用独立的对象命名空间与存储。
2. 将当前版本部署到该 Preview，执行会创建会话和对象状态的代表性操作。
3. 向同一个 Preview 部署 Pi 1.8 对应的升级版本，不要换一个新 Preview 来代替。
4. 观察对象能否启动，并验证会话读取、后续写入及关键业务路径。
5. 检查 Worker 若从 `env` 读取 Durable Object binding，Preview 是否也声明了对应 binding。

Preview 隔离降低了误改生产数据的风险，但并不自动证明迁移安全。空 Preview 没有历史数据，不能检验存量兼容性；测试数据也未必覆盖生产中所有 `operationId` 边界值。若对象行为依赖特定历史状态，验证样本就应覆盖这些状态。升级说明没有声称 Preview 可以复制生产数据，因此不能把 Preview 通过误写成“生产存量已完整扫描”。

## 把回滚改成前向修复

当新格式已写入后，降级到 Pi 1.6 并不是当然可行的恢复手段。Cloudflare 的升级说明明确提醒：不要回到 Agents SDK 0.34；如果部署出现问题，应部署基于 Agents SDK 0.35.1 的修复版本，而不是回滚到旧版本。换言之，回退应用代码与回退数据格式是两件事，前者不能自动撤销后者。

这会改变发布预案的内容。预案至少需要标注不可逆操作发生的时点、升级后仍兼容新格式的修复版本，以及故障时如何暂停继续写入并完成诊断。若业务要求严格可回退，就必须在升级前另行设计并验证数据恢复方案；不能把“旧镜像仍在”当成“旧版本仍可安全启动”。现有材料没有提供通用的数据逆向迁移或备份恢复步骤，具体方案必须依赖应用自己的数据模型与官方支持能力，不能凭空假设存在一键反向转换。

还有一个容易混淆的边界：同一篇 Cloudflare 说明指出 OpenCode harness 在新版本首次启动后也会改变存储表结构，且不支持回退到更早版本。Pi 的格式变化和 OpenCode 的表结构变化是不同路径，不应把其中一个的迁移细节套用到另一个；但它们共同说明，升级决策必须把“首次启动时写入了什么”纳入评审，而不只是对照依赖版本号。

## 发布前检查：让验证覆盖状态，而不只是部署

一个可执行的检查清单可以按“兼容性、演练、处置”三组组织：

- **兼容性**：确认目标 SDK 与运行时版本；检查应用生成的 `operationId`；盘点存量数据是否可能包含空值、NUL 或孤立代理项。
- **演练**：使用同一个 Preview 先运行旧版本、创建状态，再部署升级版本；检查 Preview 的 binding；验证有历史会话的对象启动与读写。
- **处置**：明确升级后禁止回到哪个版本；指定基于新运行时的修复路径；定义暂停写入、收集诊断与恢复业务的步骤。

这份清单不能替代代码审查和业务验收。比如，检查器验证的是字符串条件，不会验证对象能否启动；Preview 验证的是某组样本，不会自动覆盖全部生产数据；成功部署也不等于会话读写和业务结果正确。每个检查项都要对应它实际证明的范围，避免用“部署成功”替代“数据兼容”。

## 工程结论：发布门禁要包含状态迁移方向

对有持久化状态的服务，版本升级不应只问“新版本能不能跑”，还要问“它写下的数据，下一版本还能不能读”。若答案是单向兼容，发布过程就必须包含有状态演练，并将回滚策略改为兼容版本上的前向修复。若还不知道历史数据是否符合新约束，正确结论不是“应该没问题”，而是存量兼容性尚未验证。

判断证据等级也很重要。本文依据的是 Cloudflare 官方升级说明中的明确迁移警告与操作建议；其他项目的预览版发布信息不能代替这份针对具体存储变化的说明。以 Qwen Code 的 v0.29.7-preview.0 为例，发布页标记为 Pre-release，这种标签适合提示读者版本处于预览阶段，却不能证明 Cloudflare Pi 的数据迁移行为。选题、公告与可执行的升级事实应各自回到对应的一手材料核验。

可靠的升级不是承诺“出问题可以撤回”，而是提前确认哪些状态会改变、怎样证明存量可迁移，以及改变之后还有哪些安全的修复路径。

## 参考资料

- [Agents - Agents SDK now supports Pi 1.8 and OpenCode 2.4](https://developers.cloudflare.com/changelog/post/2026-12-08-pi-harness-pi-1-8/)
- [Release v0.29.7-preview.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.7-preview.0)
